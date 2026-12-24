# Keyword changes

What each release of the agent added, removed and changed in its keywords. The reference itself documents v3.0.3.

The 20 most recent releases are listed. The whole timeline is in `history.json`, beside this page.


## v3.0.3


### Added

- `svc/DEFAULT.blocking_post_provision`
- `svc/DEFAULT.blocking_post_run`
- `svc/DEFAULT.blocking_post_start`
- `svc/DEFAULT.blocking_post_stop`
- `svc/DEFAULT.blocking_post_unprovision`
- `svc/DEFAULT.blocking_pre_provision`
- `svc/DEFAULT.blocking_pre_run`
- `svc/DEFAULT.blocking_pre_start`
- `svc/DEFAULT.blocking_pre_stop`
- `svc/DEFAULT.blocking_pre_unprovision`
- `svc/DEFAULT.post_provision`
- `svc/DEFAULT.post_run`
- `svc/DEFAULT.post_start`
- `svc/DEFAULT.post_stop`
- `svc/DEFAULT.post_unprovision`
- `svc/DEFAULT.pre_provision`
- `svc/DEFAULT.pre_run`
- `svc/DEFAULT.pre_start`
- `svc/DEFAULT.pre_stop`
- `svc/DEFAULT.pre_unprovision`
- `vol/DEFAULT.blocking_post_provision`
- `vol/DEFAULT.blocking_post_run`
- `vol/DEFAULT.blocking_post_start`
- `vol/DEFAULT.blocking_post_stop`
- `vol/DEFAULT.blocking_post_unprovision`
- `vol/DEFAULT.blocking_pre_provision`
- `vol/DEFAULT.blocking_pre_run`
- `vol/DEFAULT.blocking_pre_start`
- `vol/DEFAULT.blocking_pre_stop`
- `vol/DEFAULT.blocking_pre_unprovision`
- `vol/DEFAULT.post_provision`
- `vol/DEFAULT.post_run`
- `vol/DEFAULT.post_start`
- `vol/DEFAULT.post_stop`
- `vol/DEFAULT.post_unprovision`
- `vol/DEFAULT.pre_provision`
- `vol/DEFAULT.pre_run`
- `vol/DEFAULT.pre_start`
- `vol/DEFAULT.pre_stop`
- `vol/DEFAULT.pre_unprovision`

### Changed

- `cluster/node.max_parallel`
  - description rewritten
- `node/node.max_parallel`
  - description rewritten
- `svc/DEFAULT.monitor_action`
  - description rewritten
- `svc/DEFAULT.priority`
  - description rewritten
- `svc/app.forking.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/app.forking.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/app.forking.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/app.forking.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/app.forking.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/app.forking.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/app.forking.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/app.forking.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/app.forking.post_provision`
  - inherit: leaf2head -> leaf
- `svc/app.forking.post_start`
  - inherit: leaf2head -> leaf
- `svc/app.forking.post_stop`
  - inherit: leaf2head -> leaf
- `svc/app.forking.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/app.forking.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/app.forking.pre_start`
  - inherit: leaf2head -> leaf
- `svc/app.forking.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/app.forking.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/app.forking.restart`
  - description rewritten
- `svc/app.simple.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/app.simple.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/app.simple.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/app.simple.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/app.simple.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/app.simple.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/app.simple.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/app.simple.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/app.simple.post_provision`
  - inherit: leaf2head -> leaf
- `svc/app.simple.post_start`
  - inherit: leaf2head -> leaf
- `svc/app.simple.post_stop`
  - inherit: leaf2head -> leaf
- `svc/app.simple.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/app.simple.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/app.simple.pre_start`
  - inherit: leaf2head -> leaf
- `svc/app.simple.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/app.simple.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/app.simple.restart`
  - description rewritten
- `svc/container.docker.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.docker.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/container.docker.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.docker.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.docker.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.docker.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.docker.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.docker.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.docker.post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.docker.post_start`
  - inherit: leaf2head -> leaf
- `svc/container.docker.post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.docker.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.docker.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.docker.pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.docker.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.docker.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.docker.restart`
  - description rewritten
- `svc/container.kvm.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.post_start`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.kvm.restart`
  - description rewritten
- `svc/container.lxc.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.post_start`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.lxc.restart`
  - description rewritten
- `svc/container.oci.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.oci.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/container.oci.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.oci.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.oci.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.oci.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.oci.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.oci.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.oci.post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.oci.post_start`
  - inherit: leaf2head -> leaf
- `svc/container.oci.post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.oci.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.oci.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.oci.pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.oci.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.oci.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.oci.restart`
  - description rewritten
- `svc/container.podman.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.podman.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/container.podman.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.podman.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.podman.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.podman.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.podman.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.podman.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.podman.post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.podman.post_start`
  - inherit: leaf2head -> leaf
- `svc/container.podman.post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.podman.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.podman.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.podman.pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.podman.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.podman.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.podman.restart`
  - description rewritten
- `svc/container.vbox.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.post_provision`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.post_start`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.post_stop`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.pre_start`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/container.vbox.restart`
  - description rewritten
- `svc/disk.crypt.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.crypt.restart`
  - description rewritten
- `svc/disk.disk.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.disk.restart`
  - description rewritten
- `svc/disk.drbd.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.drbd.restart`
  - description rewritten
- `svc/disk.hp3par.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.hp3par.restart`
  - description rewritten
- `svc/disk.loop.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.loop.restart`
  - description rewritten
- `svc/disk.lv.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.lv.restart`
  - description rewritten
- `svc/disk.lvm.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.lvm.restart`
  - description rewritten
- `svc/disk.md.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.md.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.md.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.md.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.md.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.md.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.md.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.md.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.md.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.md.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.md.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.md.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.md.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.md.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.md.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.md.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.md.restart`
  - description rewritten
- `svc/disk.rados.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.rados.restart`
  - description rewritten
- `svc/disk.raw.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.raw.restart`
  - description rewritten
- `svc/disk.sgcp_nfs_cg.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.sgcp_nfs_cg.restart`
  - description rewritten
- `svc/disk.vg.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.vg.restart`
  - description rewritten
- `svc/disk.xp8.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.xp8.restart`
  - description rewritten
- `svc/disk.zpool.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.zpool.restart`
  - description rewritten
- `svc/disk.zvol.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.post_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.post_start`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.post_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.pre_start`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/disk.zvol.restart`
  - description rewritten
- `svc/fs.9pfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.9pfs.restart`
  - description rewritten
- `svc/fs.afs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.afs.restart`
  - description rewritten
- `svc/fs.bfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.bfs.restart`
  - description rewritten
- `svc/fs.bind.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.bind.restart`
  - description rewritten
- `svc/fs.btrfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.btrfs.restart`
  - description rewritten
- `svc/fs.cephfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.cephfs.restart`
  - description rewritten
- `svc/fs.cifs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.cifs.restart`
  - description rewritten
- `svc/fs.directory.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.directory.restart`
  - description rewritten
- `svc/fs.ext2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext2.restart`
  - description rewritten
- `svc/fs.ext3.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext3.restart`
  - description rewritten
- `svc/fs.ext4.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ext4.restart`
  - description rewritten
- `svc/fs.f2fs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.f2fs.restart`
  - description rewritten
- `svc/fs.flag.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.flag.restart`
  - description rewritten
- `svc/fs.gfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs.restart`
  - description rewritten
- `svc/fs.gfs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gfs2.restart`
  - description rewritten
- `svc/fs.glusterfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.glusterfs.restart`
  - description rewritten
- `svc/fs.gpfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.gpfs.restart`
  - description rewritten
- `svc/fs.hfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfs.restart`
  - description rewritten
- `svc/fs.hfsplus.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hfsplus.restart`
  - description rewritten
- `svc/fs.hpfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.hpfs.restart`
  - description rewritten
- `svc/fs.jffs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs.restart`
  - description rewritten
- `svc/fs.jffs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jffs2.restart`
  - description rewritten
- `svc/fs.jfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs.restart`
  - description rewritten
- `svc/fs.jfs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.jfs2.restart`
  - description rewritten
- `svc/fs.lofs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.lofs.restart`
  - description rewritten
- `svc/fs.logfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.logfs.restart`
  - description rewritten
- `svc/fs.minix.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.minix.restart`
  - description rewritten
- `svc/fs.msdos.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.msdos.restart`
  - description rewritten
- `svc/fs.ncpfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ncpfs.restart`
  - description rewritten
- `svc/fs.nfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs.restart`
  - description rewritten
- `svc/fs.nfs4.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nfs4.restart`
  - description rewritten
- `svc/fs.nilfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.nilfs.restart`
  - description rewritten
- `svc/fs.none.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.none.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.none.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.none.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.none.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.none.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.none.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.none.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.none.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.none.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.none.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.none.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.none.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.none.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.none.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.none.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.none.restart`
  - description rewritten
- `svc/fs.ntfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ntfs.restart`
  - description rewritten
- `svc/fs.ocfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs.restart`
  - description rewritten
- `svc/fs.ocfs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ocfs2.restart`
  - description rewritten
- `svc/fs.qnx4.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.qnx4.restart`
  - description rewritten
- `svc/fs.reiserfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs.restart`
  - description rewritten
- `svc/fs.reiserfs4.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.reiserfs4.restart`
  - description rewritten
- `svc/fs.rpc_pipefs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.rpc_pipefs.restart`
  - description rewritten
- `svc/fs.sgcp_nfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.sgcp_nfs.restart`
  - description rewritten
- `svc/fs.smbfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.smbfs.restart`
  - description rewritten
- `svc/fs.tmpfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.tmpfs.restart`
  - description rewritten
- `svc/fs.tux3.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.tux3.restart`
  - description rewritten
- `svc/fs.ufs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs.restart`
  - description rewritten
- `svc/fs.ufs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.ufs2.restart`
  - description rewritten
- `svc/fs.umsdos.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.umsdos.restart`
  - description rewritten
- `svc/fs.vfat.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.vfat.restart`
  - description rewritten
- `svc/fs.vxfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.vxfs.restart`
  - description rewritten
- `svc/fs.xfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.xfs.restart`
  - description rewritten
- `svc/fs.xia.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.xia.restart`
  - description rewritten
- `svc/fs.zfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/fs.zfs.restart`
  - description rewritten
- `svc/ip.cni.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.cni.restart`
  - description rewritten
- `svc/ip.cni.wait_dns`
  - description rewritten
- `svc/ip.docker.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.docker.restart`
  - description rewritten
- `svc/ip.docker.wait_dns`
  - description rewritten
- `svc/ip.host.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.host.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.host.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.host.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.host.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.host.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.host.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.host.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.host.post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.host.post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.host.post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.host.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.host.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.host.pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.host.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.host.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.host.restart`
  - description rewritten
- `svc/ip.host.wait_dns`
  - description rewritten
- `svc/ip.netns.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.netns.restart`
  - description rewritten
- `svc/ip.netns.wait_dns`
  - description rewritten
- `svc/ip.route.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.route.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.route.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.route.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.route.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.route.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.route.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.route.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.route.post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.route.post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.route.post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.route.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.route.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.route.pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.route.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.route.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.route.restart`
  - description rewritten
- `svc/ip.rule.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.rule.restart`
  - description rewritten
- `svc/ip.sgcp_dnsalias.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.post_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.post_start`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.post_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.pre_start`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/ip.sgcp_dnsalias.restart`
  - description rewritten
- `svc/share.nfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.post_stop`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/share.nfs.restart`
  - description rewritten
- `svc/sync.btrfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfssnap.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfssnap.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfssnap.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfssnap.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfssnap.post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfssnap.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfssnap.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.btrfssnap.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.rsync.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.rsync.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.rsync.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.rsync.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.rsync.post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.rsync.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.rsync.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.rsync.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.store.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.store.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.store.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.store.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.store.post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.store.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.store.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.store.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsnapvx.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsnapvx.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsnapvx.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsnapvx.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsnapvx.post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsnapvx.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsnapvx.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsnapvx.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.post_start`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.pre_start`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.symsrdfs.restart`
  - description rewritten
- `svc/sync.zfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfs.post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfs.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfssnap.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfssnap.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfssnap.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfssnap.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfssnap.post_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfssnap.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfssnap.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/sync.zfssnap.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.acme.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.acme.blocking_post_run`
  - inherit: leaf2head -> leaf
- `svc/task.acme.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.acme.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.acme.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.acme.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.acme.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.acme.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.acme.post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.acme.post_run`
  - inherit: leaf2head -> leaf
- `svc/task.acme.post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.acme.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.acme.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.acme.pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.acme.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.acme.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.docker.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.docker.blocking_post_run`
  - inherit: leaf2head -> leaf
- `svc/task.docker.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.docker.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.docker.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.docker.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.docker.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.docker.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.docker.post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.docker.post_run`
  - inherit: leaf2head -> leaf
- `svc/task.docker.post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.docker.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.docker.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.docker.pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.docker.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.docker.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.host.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.host.blocking_post_run`
  - inherit: leaf2head -> leaf
- `svc/task.host.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.host.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.host.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.host.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.host.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.host.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.host.post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.host.post_run`
  - inherit: leaf2head -> leaf
- `svc/task.host.post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.host.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.host.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.host.pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.host.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.host.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.oci.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.oci.blocking_post_run`
  - inherit: leaf2head -> leaf
- `svc/task.oci.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.oci.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.oci.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.oci.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.oci.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.oci.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.oci.post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.oci.post_run`
  - inherit: leaf2head -> leaf
- `svc/task.oci.post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.oci.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.oci.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.oci.pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.oci.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.oci.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.podman.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.podman.blocking_post_run`
  - inherit: leaf2head -> leaf
- `svc/task.podman.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.podman.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.podman.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.podman.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.podman.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.podman.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.podman.post_provision`
  - inherit: leaf2head -> leaf
- `svc/task.podman.post_run`
  - inherit: leaf2head -> leaf
- `svc/task.podman.post_stop`
  - inherit: leaf2head -> leaf
- `svc/task.podman.post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/task.podman.pre_provision`
  - inherit: leaf2head -> leaf
- `svc/task.podman.pre_run`
  - inherit: leaf2head -> leaf
- `svc/task.podman.pre_stop`
  - inherit: leaf2head -> leaf
- `svc/task.podman.pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/volume..blocking_post_provision`
  - inherit: leaf2head -> leaf
- `svc/volume..blocking_post_start`
  - inherit: leaf2head -> leaf
- `svc/volume..blocking_post_stop`
  - inherit: leaf2head -> leaf
- `svc/volume..blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/volume..blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `svc/volume..blocking_pre_start`
  - inherit: leaf2head -> leaf
- `svc/volume..blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `svc/volume..blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/volume..post_provision`
  - inherit: leaf2head -> leaf
- `svc/volume..post_start`
  - inherit: leaf2head -> leaf
- `svc/volume..post_stop`
  - inherit: leaf2head -> leaf
- `svc/volume..post_unprovision`
  - inherit: leaf2head -> leaf
- `svc/volume..pre_provision`
  - inherit: leaf2head -> leaf
- `svc/volume..pre_start`
  - inherit: leaf2head -> leaf
- `svc/volume..pre_stop`
  - inherit: leaf2head -> leaf
- `svc/volume..pre_unprovision`
  - inherit: leaf2head -> leaf
- `svc/volume..restart`
  - description rewritten
- `vol/DEFAULT.monitor_action`
  - description rewritten
- `vol/disk.crypt.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.crypt.restart`
  - description rewritten
- `vol/disk.disk.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.disk.restart`
  - description rewritten
- `vol/disk.drbd.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.drbd.restart`
  - description rewritten
- `vol/disk.hp3par.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.hp3par.restart`
  - description rewritten
- `vol/disk.loop.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.loop.restart`
  - description rewritten
- `vol/disk.lv.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.lv.restart`
  - description rewritten
- `vol/disk.lvm.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.lvm.restart`
  - description rewritten
- `vol/disk.md.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.md.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.md.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.md.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.md.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.md.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.md.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.md.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.md.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.md.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.md.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.md.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.md.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.md.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.md.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.md.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.md.restart`
  - description rewritten
- `vol/disk.rados.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.rados.restart`
  - description rewritten
- `vol/disk.raw.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.raw.restart`
  - description rewritten
- `vol/disk.sgcp_nfs_cg.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.sgcp_nfs_cg.restart`
  - description rewritten
- `vol/disk.vg.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.vg.restart`
  - description rewritten
- `vol/disk.xp8.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.xp8.restart`
  - description rewritten
- `vol/disk.zpool.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.zpool.restart`
  - description rewritten
- `vol/disk.zvol.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.post_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.post_start`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.post_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.pre_start`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/disk.zvol.restart`
  - description rewritten
- `vol/fs.9pfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.restart`
  - description rewritten
- `vol/fs.afs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.afs.restart`
  - description rewritten
- `vol/fs.bfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.bfs.restart`
  - description rewritten
- `vol/fs.bind.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.bind.restart`
  - description rewritten
- `vol/fs.btrfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.btrfs.restart`
  - description rewritten
- `vol/fs.cephfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.cephfs.restart`
  - description rewritten
- `vol/fs.cifs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.cifs.restart`
  - description rewritten
- `vol/fs.directory.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.directory.restart`
  - description rewritten
- `vol/fs.ext2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext2.restart`
  - description rewritten
- `vol/fs.ext3.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext3.restart`
  - description rewritten
- `vol/fs.ext4.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ext4.restart`
  - description rewritten
- `vol/fs.f2fs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.f2fs.restart`
  - description rewritten
- `vol/fs.flag.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.flag.restart`
  - description rewritten
- `vol/fs.gfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs.restart`
  - description rewritten
- `vol/fs.gfs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gfs2.restart`
  - description rewritten
- `vol/fs.glusterfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.glusterfs.restart`
  - description rewritten
- `vol/fs.gpfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.gpfs.restart`
  - description rewritten
- `vol/fs.hfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfs.restart`
  - description rewritten
- `vol/fs.hfsplus.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hfsplus.restart`
  - description rewritten
- `vol/fs.hpfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.hpfs.restart`
  - description rewritten
- `vol/fs.jffs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs.restart`
  - description rewritten
- `vol/fs.jffs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jffs2.restart`
  - description rewritten
- `vol/fs.jfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs.restart`
  - description rewritten
- `vol/fs.jfs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.jfs2.restart`
  - description rewritten
- `vol/fs.lofs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.lofs.restart`
  - description rewritten
- `vol/fs.logfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.logfs.restart`
  - description rewritten
- `vol/fs.minix.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.minix.restart`
  - description rewritten
- `vol/fs.msdos.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.msdos.restart`
  - description rewritten
- `vol/fs.ncpfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ncpfs.restart`
  - description rewritten
- `vol/fs.nfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs.restart`
  - description rewritten
- `vol/fs.nfs4.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nfs4.restart`
  - description rewritten
- `vol/fs.nilfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.nilfs.restart`
  - description rewritten
- `vol/fs.none.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.none.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.none.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.none.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.none.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.none.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.none.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.none.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.none.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.none.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.none.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.none.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.none.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.none.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.none.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.none.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.none.restart`
  - description rewritten
- `vol/fs.ntfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ntfs.restart`
  - description rewritten
- `vol/fs.ocfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs.restart`
  - description rewritten
- `vol/fs.ocfs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ocfs2.restart`
  - description rewritten
- `vol/fs.qnx4.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.qnx4.restart`
  - description rewritten
- `vol/fs.reiserfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs.restart`
  - description rewritten
- `vol/fs.reiserfs4.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.reiserfs4.restart`
  - description rewritten
- `vol/fs.rpc_pipefs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.rpc_pipefs.restart`
  - description rewritten
- `vol/fs.sgcp_nfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.sgcp_nfs.restart`
  - description rewritten
- `vol/fs.smbfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.smbfs.restart`
  - description rewritten
- `vol/fs.tmpfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.tmpfs.restart`
  - description rewritten
- `vol/fs.tux3.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.tux3.restart`
  - description rewritten
- `vol/fs.ufs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs.restart`
  - description rewritten
- `vol/fs.ufs2.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.ufs2.restart`
  - description rewritten
- `vol/fs.umsdos.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.umsdos.restart`
  - description rewritten
- `vol/fs.vfat.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.vfat.restart`
  - description rewritten
- `vol/fs.vxfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.vxfs.restart`
  - description rewritten
- `vol/fs.xfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.xfs.restart`
  - description rewritten
- `vol/fs.xia.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.xia.restart`
  - description rewritten
- `vol/fs.zfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/fs.zfs.restart`
  - description rewritten
- `vol/ip.sgcp_dnsalias.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.post_provision`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.post_start`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.post_stop`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.pre_start`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/ip.sgcp_dnsalias.restart`
  - description rewritten
- `vol/share.nfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.post_stop`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/share.nfs.restart`
  - description rewritten
- `vol/sync.btrfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfssnap.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfssnap.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfssnap.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfssnap.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfssnap.post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfssnap.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfssnap.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.btrfssnap.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.rsync.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.rsync.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.rsync.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.rsync.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.rsync.post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.rsync.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.rsync.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.rsync.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.store.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.store.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.store.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.store.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.store.post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.store.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.store.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.store.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsnapvx.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsnapvx.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsnapvx.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsnapvx.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsnapvx.post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsnapvx.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsnapvx.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsnapvx.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.post_start`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.pre_start`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.symsrdfs.restart`
  - description rewritten
- `vol/sync.zfs.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfs.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfs.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfs.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfs.post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfs.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfs.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfs.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfssnap.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfssnap.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfssnap.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfssnap.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfssnap.post_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfssnap.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfssnap.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/sync.zfssnap.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.docker.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/task.docker.blocking_post_run`
  - inherit: leaf2head -> leaf
- `vol/task.docker.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/task.docker.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.docker.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/task.docker.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `vol/task.docker.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/task.docker.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.docker.post_provision`
  - inherit: leaf2head -> leaf
- `vol/task.docker.post_run`
  - inherit: leaf2head -> leaf
- `vol/task.docker.post_stop`
  - inherit: leaf2head -> leaf
- `vol/task.docker.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.docker.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/task.docker.pre_run`
  - inherit: leaf2head -> leaf
- `vol/task.docker.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/task.docker.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.host.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/task.host.blocking_post_run`
  - inherit: leaf2head -> leaf
- `vol/task.host.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/task.host.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.host.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/task.host.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `vol/task.host.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/task.host.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.host.post_provision`
  - inherit: leaf2head -> leaf
- `vol/task.host.post_run`
  - inherit: leaf2head -> leaf
- `vol/task.host.post_stop`
  - inherit: leaf2head -> leaf
- `vol/task.host.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.host.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/task.host.pre_run`
  - inherit: leaf2head -> leaf
- `vol/task.host.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/task.host.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.oci.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/task.oci.blocking_post_run`
  - inherit: leaf2head -> leaf
- `vol/task.oci.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/task.oci.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.oci.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/task.oci.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `vol/task.oci.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/task.oci.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.oci.post_provision`
  - inherit: leaf2head -> leaf
- `vol/task.oci.post_run`
  - inherit: leaf2head -> leaf
- `vol/task.oci.post_stop`
  - inherit: leaf2head -> leaf
- `vol/task.oci.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.oci.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/task.oci.pre_run`
  - inherit: leaf2head -> leaf
- `vol/task.oci.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/task.oci.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.podman.blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/task.podman.blocking_post_run`
  - inherit: leaf2head -> leaf
- `vol/task.podman.blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/task.podman.blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.podman.blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/task.podman.blocking_pre_run`
  - inherit: leaf2head -> leaf
- `vol/task.podman.blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/task.podman.blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.podman.post_provision`
  - inherit: leaf2head -> leaf
- `vol/task.podman.post_run`
  - inherit: leaf2head -> leaf
- `vol/task.podman.post_stop`
  - inherit: leaf2head -> leaf
- `vol/task.podman.post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/task.podman.pre_provision`
  - inherit: leaf2head -> leaf
- `vol/task.podman.pre_run`
  - inherit: leaf2head -> leaf
- `vol/task.podman.pre_stop`
  - inherit: leaf2head -> leaf
- `vol/task.podman.pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/volume..blocking_post_provision`
  - inherit: leaf2head -> leaf
- `vol/volume..blocking_post_start`
  - inherit: leaf2head -> leaf
- `vol/volume..blocking_post_stop`
  - inherit: leaf2head -> leaf
- `vol/volume..blocking_post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/volume..blocking_pre_provision`
  - inherit: leaf2head -> leaf
- `vol/volume..blocking_pre_start`
  - inherit: leaf2head -> leaf
- `vol/volume..blocking_pre_stop`
  - inherit: leaf2head -> leaf
- `vol/volume..blocking_pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/volume..post_provision`
  - inherit: leaf2head -> leaf
- `vol/volume..post_start`
  - inherit: leaf2head -> leaf
- `vol/volume..post_stop`
  - inherit: leaf2head -> leaf
- `vol/volume..post_unprovision`
  - inherit: leaf2head -> leaf
- `vol/volume..pre_provision`
  - inherit: leaf2head -> leaf
- `vol/volume..pre_start`
  - inherit: leaf2head -> leaf
- `vol/volume..pre_stop`
  - inherit: leaf2head -> leaf
- `vol/volume..pre_unprovision`
  - inherit: leaf2head -> leaf
- `vol/volume..restart`
  - description rewritten

## v3.0.2


### Added

- `cluster/listener.ui`
- `cluster/node.oci`
- `cluster/switch.schedule`
- `node/listener.ui`
- `node/node.cpu_cores`

### Changed

- `node/node.oci`
  - description rewritten
- `svc/DEFAULT.timeout`
  - description rewritten
- `svc/task.acme.run_timeout`
  - description rewritten
- `svc/task.acme.timeout`
  - description rewritten
- `svc/task.docker.run_timeout`
  - description rewritten
- `svc/task.docker.timeout`
  - description rewritten
- `svc/task.host.run_timeout`
  - description rewritten
- `svc/task.host.timeout`
  - description rewritten
- `svc/task.oci.run_timeout`
  - description rewritten
- `svc/task.oci.timeout`
  - description rewritten
- `svc/task.podman.run_timeout`
  - description rewritten
- `svc/task.podman.timeout`
  - description rewritten
- `vol/DEFAULT.timeout`
  - description rewritten
- `vol/task.docker.run_timeout`
  - description rewritten
- `vol/task.docker.timeout`
  - description rewritten
- `vol/task.host.run_timeout`
  - description rewritten
- `vol/task.host.timeout`
  - description rewritten
- `vol/task.oci.run_timeout`
  - description rewritten
- `vol/task.oci.timeout`
  - description rewritten
- `vol/task.podman.run_timeout`
  - description rewritten
- `vol/task.podman.timeout`
  - description rewritten

## v3.0.1


### Added

- `cluster/collector.actions`
- `node/collector.actions`

### Changed

- `cluster/listener.dns_port`
  - default: 953 -> 335
  - description rewritten
- `cluster/node.collector_timeout`
  - default: 5s -> 10s
- `cluster/node.dblog`
  - description rewritten
- `node/listener.dns_port`
  - default: 953 -> 335
  - description rewritten
- `node/node.collector_timeout`
  - default: 5s -> 10s
- `node/node.dblog`
  - description rewritten

## v3.0.0

No keyword changed.

## v3.0.0-rc80


### Added

- `cluster/array.ceph.client_id`
- `cluster/array.ceph.keyring`
- `cluster/array.ceph.mon_host`
- `cluster/pool.rados.array`
- `node/array.ceph.client_id`
- `node/array.ceph.keyring`
- `node/array.ceph.mon_host`
- `node/pool.rados.array`
- `svc/disk.rados.array`
- `usr/DEFAULT.share`
- `vol/disk.rados.array`

### Changed

- `cluster/array.schedule`
  - description rewritten
- `cluster/array.type`
  - candidates: freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio -> ceph, freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio
- `cluster/switch.brocade.key`
  - description rewritten
- `cluster/switch.brocade.password`
  - description rewritten
- `node/array.schedule`
  - description rewritten
- `node/array.type`
  - candidates: freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio -> ceph, freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio
- `node/switch.brocade.key`
  - description rewritten
- `node/switch.brocade.password`
  - description rewritten
- `node/switch.schedule`
  - description rewritten
- `sec/DEFAULT.email`
  - description rewritten
- `svc/DEFAULT.restore_from`
  - description rewritten
- `svc/app.forking.tags`
  - description rewritten
- `svc/app.simple.tags`
  - description rewritten
- `svc/container.docker.registry`
  - description rewritten
- `svc/container.docker.scsireserv`
  - description rewritten
- `svc/container.docker.tags`
  - description rewritten
- `svc/container.kvm.network`
  - description rewritten
- `svc/container.kvm.scsireserv`
  - description rewritten
- `svc/container.kvm.tags`
  - description rewritten
- `svc/container.lxc.scsireserv`
  - description rewritten
- `svc/container.lxc.tags`
  - description rewritten
- `svc/container.oci.registry`
  - description rewritten
- `svc/container.oci.scsireserv`
  - description rewritten
- `svc/container.oci.tags`
  - description rewritten
- `svc/container.podman.registry`
  - description rewritten
- `svc/container.podman.scsireserv`
  - description rewritten
- `svc/container.podman.tags`
  - description rewritten
- `svc/container.vbox.scsireserv`
  - description rewritten
- `svc/container.vbox.tags`
  - description rewritten
- `svc/disk.crypt.scsireserv`
  - description rewritten
- `svc/disk.crypt.tags`
  - description rewritten
- `svc/disk.disk.scsireserv`
  - description rewritten
- `svc/disk.disk.tags`
  - description rewritten
- `svc/disk.drbd.network`
  - description rewritten
- `svc/disk.drbd.scsireserv`
  - description rewritten
- `svc/disk.drbd.tags`
  - description rewritten
- `svc/disk.hp3par.scsireserv`
  - description rewritten
- `svc/disk.hp3par.tags`
  - description rewritten
- `svc/disk.loop.scsireserv`
  - description rewritten
- `svc/disk.loop.tags`
  - description rewritten
- `svc/disk.lv.scsireserv`
  - description rewritten
- `svc/disk.lv.tags`
  - description rewritten
- `svc/disk.lvm.scsireserv`
  - description rewritten
- `svc/disk.lvm.tags`
  - description rewritten
- `svc/disk.md.scsireserv`
  - description rewritten
- `svc/disk.md.tags`
  - description rewritten
- `svc/disk.rados.scsireserv`
  - description rewritten
- `svc/disk.rados.tags`
  - description rewritten
- `svc/disk.raw.scsireserv`
  - description rewritten
- `svc/disk.raw.tags`
  - description rewritten
- `svc/disk.sgcp_nfs_cg.tags`
  - description rewritten
- `svc/disk.vg.scsireserv`
  - description rewritten
- `svc/disk.vg.tags`
  - description rewritten
- `svc/disk.xp8.tags`
  - description rewritten
- `svc/disk.zpool.scsireserv`
  - description rewritten
- `svc/disk.zpool.tags`
  - description rewritten
- `svc/disk.zvol.scsireserv`
  - description rewritten
- `svc/disk.zvol.tags`
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.9pfs.scsireserv`
  - description rewritten
- `svc/fs.9pfs.tags`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.afs.scsireserv`
  - description rewritten
- `svc/fs.afs.tags`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bfs.scsireserv`
  - description rewritten
- `svc/fs.bfs.tags`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.bind.scsireserv`
  - description rewritten
- `svc/fs.bind.tags`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.btrfs.scsireserv`
  - description rewritten
- `svc/fs.btrfs.tags`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cephfs.scsireserv`
  - description rewritten
- `svc/fs.cephfs.tags`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.cifs.scsireserv`
  - description rewritten
- `svc/fs.cifs.tags`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.directory.tags`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext2.scsireserv`
  - description rewritten
- `svc/fs.ext2.tags`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext3.scsireserv`
  - description rewritten
- `svc/fs.ext3.tags`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.ext4.scsireserv`
  - description rewritten
- `svc/fs.ext4.tags`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.f2fs.scsireserv`
  - description rewritten
- `svc/fs.f2fs.tags`
  - description rewritten
- `svc/fs.flag.tags`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs.scsireserv`
  - description rewritten
- `svc/fs.gfs.tags`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.gfs2.scsireserv`
  - description rewritten
- `svc/fs.gfs2.tags`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.glusterfs.scsireserv`
  - description rewritten
- `svc/fs.glusterfs.tags`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.gpfs.scsireserv`
  - description rewritten
- `svc/fs.gpfs.tags`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfs.scsireserv`
  - description rewritten
- `svc/fs.hfs.tags`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hfsplus.scsireserv`
  - description rewritten
- `svc/fs.hfsplus.tags`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.hpfs.scsireserv`
  - description rewritten
- `svc/fs.hpfs.tags`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs.scsireserv`
  - description rewritten
- `svc/fs.jffs.tags`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jffs2.scsireserv`
  - description rewritten
- `svc/fs.jffs2.tags`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs.scsireserv`
  - description rewritten
- `svc/fs.jfs.tags`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.jfs2.scsireserv`
  - description rewritten
- `svc/fs.jfs2.tags`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.lofs.scsireserv`
  - description rewritten
- `svc/fs.lofs.tags`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.logfs.scsireserv`
  - description rewritten
- `svc/fs.logfs.tags`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.minix.scsireserv`
  - description rewritten
- `svc/fs.minix.tags`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.msdos.scsireserv`
  - description rewritten
- `svc/fs.msdos.tags`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.ncpfs.scsireserv`
  - description rewritten
- `svc/fs.ncpfs.tags`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs.scsireserv`
  - description rewritten
- `svc/fs.nfs.tags`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nfs4.scsireserv`
  - description rewritten
- `svc/fs.nfs4.tags`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.nilfs.scsireserv`
  - description rewritten
- `svc/fs.nilfs.tags`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.none.scsireserv`
  - description rewritten
- `svc/fs.none.tags`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ntfs.scsireserv`
  - description rewritten
- `svc/fs.ntfs.tags`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs.scsireserv`
  - description rewritten
- `svc/fs.ocfs.tags`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.ocfs2.scsireserv`
  - description rewritten
- `svc/fs.ocfs2.tags`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.qnx4.scsireserv`
  - description rewritten
- `svc/fs.qnx4.tags`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs.scsireserv`
  - description rewritten
- `svc/fs.reiserfs.tags`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.reiserfs4.scsireserv`
  - description rewritten
- `svc/fs.reiserfs4.tags`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.rpc_pipefs.scsireserv`
  - description rewritten
- `svc/fs.rpc_pipefs.tags`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.tags`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.smbfs.scsireserv`
  - description rewritten
- `svc/fs.smbfs.tags`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tmpfs.scsireserv`
  - description rewritten
- `svc/fs.tmpfs.tags`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.tux3.scsireserv`
  - description rewritten
- `svc/fs.tux3.tags`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs.scsireserv`
  - description rewritten
- `svc/fs.ufs.tags`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.ufs2.scsireserv`
  - description rewritten
- `svc/fs.ufs2.tags`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.umsdos.scsireserv`
  - description rewritten
- `svc/fs.umsdos.tags`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vfat.scsireserv`
  - description rewritten
- `svc/fs.vfat.tags`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.vxfs.scsireserv`
  - description rewritten
- `svc/fs.vxfs.tags`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xfs.scsireserv`
  - description rewritten
- `svc/fs.xfs.tags`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.xia.scsireserv`
  - description rewritten
- `svc/fs.xia.tags`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/fs.zfs.tags`
  - description rewritten
- `svc/ip.cni.network`
  - description rewritten
- `svc/ip.cni.tags`
  - description rewritten
- `svc/ip.docker.network`
  - description rewritten
- `svc/ip.docker.tags`
  - description rewritten
- `svc/ip.host.netmask`
  - description rewritten
- `svc/ip.host.network`
  - description rewritten
- `svc/ip.host.tags`
  - description rewritten
- `svc/ip.netns.network`
  - description rewritten
- `svc/ip.netns.tags`
  - description rewritten
- `svc/ip.route.tags`
  - description rewritten
- `svc/ip.rule.tags`
  - description rewritten
- `svc/ip.sgcp_dnsalias.tags`
  - description rewritten
- `svc/share.nfs.tags`
  - description rewritten
- `svc/sync.btrfs.tags`
  - description rewritten
- `svc/sync.btrfssnap.tags`
  - description rewritten
- `svc/sync.rsync.tags`
  - description rewritten
- `svc/sync.store.store`
  - description rewritten
- `svc/sync.store.tags`
  - description rewritten
- `svc/sync.symsnapvx.tags`
  - description rewritten
- `svc/sync.symsrdfs.tags`
  - description rewritten
- `svc/sync.zfs.tags`
  - description rewritten
- `svc/sync.zfssnap.tags`
  - description rewritten
- `svc/task.acme.tags`
  - description rewritten
- `svc/task.docker.registry`
  - description rewritten
- `svc/task.docker.tags`
  - description rewritten
- `svc/task.host.tags`
  - description rewritten
- `svc/task.oci.registry`
  - description rewritten
- `svc/task.oci.tags`
  - description rewritten
- `svc/task.podman.registry`
  - description rewritten
- `svc/task.podman.tags`
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `svc/volume..nodes`
  - default: {.nodes} -> unset
- `svc/volume..tags`
  - description rewritten
- `usr/DEFAULT.email`
  - description rewritten
- `vol/DEFAULT.restore_from`
  - description rewritten
- `vol/disk.crypt.scsireserv`
  - description rewritten
- `vol/disk.crypt.tags`
  - description rewritten
- `vol/disk.disk.scsireserv`
  - description rewritten
- `vol/disk.disk.tags`
  - description rewritten
- `vol/disk.drbd.network`
  - description rewritten
- `vol/disk.drbd.scsireserv`
  - description rewritten
- `vol/disk.drbd.tags`
  - description rewritten
- `vol/disk.hp3par.scsireserv`
  - description rewritten
- `vol/disk.hp3par.tags`
  - description rewritten
- `vol/disk.loop.scsireserv`
  - description rewritten
- `vol/disk.loop.tags`
  - description rewritten
- `vol/disk.lv.scsireserv`
  - description rewritten
- `vol/disk.lv.tags`
  - description rewritten
- `vol/disk.lvm.scsireserv`
  - description rewritten
- `vol/disk.lvm.tags`
  - description rewritten
- `vol/disk.md.scsireserv`
  - description rewritten
- `vol/disk.md.tags`
  - description rewritten
- `vol/disk.rados.scsireserv`
  - description rewritten
- `vol/disk.rados.tags`
  - description rewritten
- `vol/disk.raw.scsireserv`
  - description rewritten
- `vol/disk.raw.tags`
  - description rewritten
- `vol/disk.sgcp_nfs_cg.tags`
  - description rewritten
- `vol/disk.vg.scsireserv`
  - description rewritten
- `vol/disk.vg.tags`
  - description rewritten
- `vol/disk.xp8.tags`
  - description rewritten
- `vol/disk.zpool.scsireserv`
  - description rewritten
- `vol/disk.zpool.tags`
  - description rewritten
- `vol/disk.zvol.scsireserv`
  - description rewritten
- `vol/disk.zvol.tags`
  - description rewritten
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.9pfs.scsireserv`
  - description rewritten
- `vol/fs.9pfs.tags`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.afs.scsireserv`
  - description rewritten
- `vol/fs.afs.tags`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bfs.scsireserv`
  - description rewritten
- `vol/fs.bfs.tags`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.bind.scsireserv`
  - description rewritten
- `vol/fs.bind.tags`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.btrfs.scsireserv`
  - description rewritten
- `vol/fs.btrfs.tags`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cephfs.scsireserv`
  - description rewritten
- `vol/fs.cephfs.tags`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.cifs.scsireserv`
  - description rewritten
- `vol/fs.cifs.tags`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.directory.tags`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext2.scsireserv`
  - description rewritten
- `vol/fs.ext2.tags`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext3.scsireserv`
  - description rewritten
- `vol/fs.ext3.tags`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.ext4.scsireserv`
  - description rewritten
- `vol/fs.ext4.tags`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.f2fs.scsireserv`
  - description rewritten
- `vol/fs.f2fs.tags`
  - description rewritten
- `vol/fs.flag.tags`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs.scsireserv`
  - description rewritten
- `vol/fs.gfs.tags`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.gfs2.scsireserv`
  - description rewritten
- `vol/fs.gfs2.tags`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.glusterfs.scsireserv`
  - description rewritten
- `vol/fs.glusterfs.tags`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.gpfs.scsireserv`
  - description rewritten
- `vol/fs.gpfs.tags`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfs.scsireserv`
  - description rewritten
- `vol/fs.hfs.tags`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hfsplus.scsireserv`
  - description rewritten
- `vol/fs.hfsplus.tags`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.hpfs.scsireserv`
  - description rewritten
- `vol/fs.hpfs.tags`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs.scsireserv`
  - description rewritten
- `vol/fs.jffs.tags`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jffs2.scsireserv`
  - description rewritten
- `vol/fs.jffs2.tags`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs.scsireserv`
  - description rewritten
- `vol/fs.jfs.tags`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.jfs2.scsireserv`
  - description rewritten
- `vol/fs.jfs2.tags`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.lofs.scsireserv`
  - description rewritten
- `vol/fs.lofs.tags`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.logfs.scsireserv`
  - description rewritten
- `vol/fs.logfs.tags`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.minix.scsireserv`
  - description rewritten
- `vol/fs.minix.tags`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.msdos.scsireserv`
  - description rewritten
- `vol/fs.msdos.tags`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.ncpfs.scsireserv`
  - description rewritten
- `vol/fs.ncpfs.tags`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs.scsireserv`
  - description rewritten
- `vol/fs.nfs.tags`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nfs4.scsireserv`
  - description rewritten
- `vol/fs.nfs4.tags`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.nilfs.scsireserv`
  - description rewritten
- `vol/fs.nilfs.tags`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.none.scsireserv`
  - description rewritten
- `vol/fs.none.tags`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ntfs.scsireserv`
  - description rewritten
- `vol/fs.ntfs.tags`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs.scsireserv`
  - description rewritten
- `vol/fs.ocfs.tags`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.ocfs2.scsireserv`
  - description rewritten
- `vol/fs.ocfs2.tags`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.qnx4.scsireserv`
  - description rewritten
- `vol/fs.qnx4.tags`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs.scsireserv`
  - description rewritten
- `vol/fs.reiserfs.tags`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.reiserfs4.scsireserv`
  - description rewritten
- `vol/fs.reiserfs4.tags`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.rpc_pipefs.scsireserv`
  - description rewritten
- `vol/fs.rpc_pipefs.tags`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.tags`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.smbfs.scsireserv`
  - description rewritten
- `vol/fs.smbfs.tags`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tmpfs.scsireserv`
  - description rewritten
- `vol/fs.tmpfs.tags`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.tux3.scsireserv`
  - description rewritten
- `vol/fs.tux3.tags`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs.scsireserv`
  - description rewritten
- `vol/fs.ufs.tags`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.ufs2.scsireserv`
  - description rewritten
- `vol/fs.ufs2.tags`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.umsdos.scsireserv`
  - description rewritten
- `vol/fs.umsdos.tags`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vfat.scsireserv`
  - description rewritten
- `vol/fs.vfat.tags`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.vxfs.scsireserv`
  - description rewritten
- `vol/fs.vxfs.tags`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xfs.scsireserv`
  - description rewritten
- `vol/fs.xfs.tags`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.xia.scsireserv`
  - description rewritten
- `vol/fs.xia.tags`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/fs.zfs.tags`
  - description rewritten
- `vol/ip.sgcp_dnsalias.tags`
  - description rewritten
- `vol/share.nfs.tags`
  - description rewritten
- `vol/sync.btrfs.tags`
  - description rewritten
- `vol/sync.btrfssnap.tags`
  - description rewritten
- `vol/sync.rsync.tags`
  - description rewritten
- `vol/sync.store.store`
  - description rewritten
- `vol/sync.store.tags`
  - description rewritten
- `vol/sync.symsnapvx.tags`
  - description rewritten
- `vol/sync.symsrdfs.tags`
  - description rewritten
- `vol/sync.zfs.tags`
  - description rewritten
- `vol/sync.zfssnap.tags`
  - description rewritten
- `vol/task.docker.registry`
  - description rewritten
- `vol/task.docker.tags`
  - description rewritten
- `vol/task.host.tags`
  - description rewritten
- `vol/task.oci.registry`
  - description rewritten
- `vol/task.oci.tags`
  - description rewritten
- `vol/task.podman.registry`
  - description rewritten
- `vol/task.podman.tags`
  - description rewritten
- `vol/volume..install`
  - description rewritten
- `vol/volume..nodes`
  - default: {.nodes} -> unset
- `vol/volume..tags`
  - description rewritten

## v3.0.0-rc76


### Added

- `cluster/cluster.dns_contact`
- `cluster/cluster.dns_expire`
- `cluster/cluster.dns_zone`
- `cluster/listener.dns_addr`
- `cluster/listener.dns_notify_port`
- `cluster/listener.dns_port`
- `cluster/listener.dns_uid`
- `node/cluster.dns_contact`
- `node/cluster.dns_expire`
- `node/cluster.dns_zone`
- `node/listener.dns_addr`
- `node/listener.dns_notify_port`
- `node/listener.dns_port`
- `node/listener.dns_uid`
- `svc/container.docker.cap_add`
- `svc/container.docker.cap_drop`
- `svc/container.oci.cap_add`
- `svc/container.oci.cap_drop`
- `svc/container.podman.cap_add`
- `svc/container.podman.cap_drop`
- `svc/task.docker.cap_add`
- `svc/task.docker.cap_drop`
- `svc/task.oci.cap_add`
- `svc/task.oci.cap_drop`
- `svc/task.podman.cap_add`
- `svc/task.podman.cap_drop`
- `vol/task.docker.cap_add`
- `vol/task.docker.cap_drop`
- `vol/task.oci.cap_add`
- `vol/task.oci.cap_drop`
- `vol/task.podman.cap_add`
- `vol/task.podman.cap_drop`

### Changed

- `cluster/cluster.dns`
  - description rewritten
- `cluster/listener.dns_sock_gid`
  - default: 953 -> unset
  - deprecated: unset -> v3.0.0-rc76
  - description rewritten
- `cluster/listener.dns_sock_uid`
  - default: 953 -> unset
  - deprecated: unset -> v3.0.0-rc76
  - description rewritten
- `cluster/listener.tls_secs`
  - description rewritten
- `node/cluster.dns`
  - description rewritten
- `node/listener.dns_sock_gid`
  - default: 953 -> unset
  - deprecated: unset -> v3.0.0-rc76
  - description rewritten
- `node/listener.dns_sock_uid`
  - default: 953 -> unset
  - deprecated: unset -> v3.0.0-rc76
  - description rewritten
- `node/listener.tls_secs`
  - description rewritten
- `sec/DEFAULT.alt_names`
  - description rewritten
- `svc/container.docker.dns_search`
  - description rewritten
- `svc/container.docker.hostname`
  - description rewritten
- `svc/container.docker.privileged`
  - description rewritten
- `svc/container.docker.run_args`
  - description rewritten
- `svc/container.kvm.hostname`
  - description rewritten
- `svc/container.kvm.network`
  - description rewritten
- `svc/container.lxc.hostname`
  - description rewritten
- `svc/container.oci.dns_search`
  - description rewritten
- `svc/container.oci.hostname`
  - description rewritten
- `svc/container.oci.privileged`
  - description rewritten
- `svc/container.oci.run_args`
  - description rewritten
- `svc/container.podman.dns_search`
  - description rewritten
- `svc/container.podman.hostname`
  - description rewritten
- `svc/container.podman.privileged`
  - description rewritten
- `svc/container.podman.run_args`
  - description rewritten
- `svc/container.vbox.hostname`
  - description rewritten
- `svc/ip.cni.dns_name_suffix`
  - description rewritten
- `svc/ip.docker.dns_name_suffix`
  - description rewritten
- `svc/ip.netns.dns_name_suffix`
  - description rewritten
- `svc/task.acme.on`
  - description rewritten
- `svc/task.docker.dns_search`
  - description rewritten
- `svc/task.docker.hostname`
  - description rewritten
- `svc/task.docker.on`
  - description rewritten
- `svc/task.docker.privileged`
  - description rewritten
- `svc/task.docker.run_args`
  - description rewritten
- `svc/task.host.on`
  - description rewritten
- `svc/task.oci.dns_search`
  - description rewritten
- `svc/task.oci.hostname`
  - description rewritten
- `svc/task.oci.on`
  - description rewritten
- `svc/task.oci.privileged`
  - description rewritten
- `svc/task.oci.run_args`
  - description rewritten
- `svc/task.podman.dns_search`
  - description rewritten
- `svc/task.podman.hostname`
  - description rewritten
- `svc/task.podman.on`
  - description rewritten
- `svc/task.podman.privileged`
  - description rewritten
- `svc/task.podman.run_args`
  - description rewritten
- `usr/DEFAULT.alt_names`
  - description rewritten
- `vol/task.docker.dns_search`
  - description rewritten
- `vol/task.docker.hostname`
  - description rewritten
- `vol/task.docker.on`
  - description rewritten
- `vol/task.docker.privileged`
  - description rewritten
- `vol/task.docker.run_args`
  - description rewritten
- `vol/task.host.on`
  - description rewritten
- `vol/task.oci.dns_search`
  - description rewritten
- `vol/task.oci.hostname`
  - description rewritten
- `vol/task.oci.on`
  - description rewritten
- `vol/task.oci.privileged`
  - description rewritten
- `vol/task.oci.run_args`
  - description rewritten
- `vol/task.podman.dns_search`
  - description rewritten
- `vol/task.podman.hostname`
  - description rewritten
- `vol/task.podman.on`
  - description rewritten
- `vol/task.podman.privileged`
  - description rewritten
- `vol/task.podman.run_args`
  - description rewritten

## v3.0.0-rc75


### Added

- `cluster/node.endpoint_rules`
- `cluster/node.source_rules`
- `node/node.endpoint_rules`
- `node/node.source_rules`
- `registry/DEFAULT.app`
- `registry/DEFAULT.comment`
- `registry/DEFAULT.drpnodes`
- `registry/DEFAULT.env`
- `registry/DEFAULT.id`
- `registry/DEFAULT.nodes`
- `registry/DEFAULT.server`
- `registry/DEFAULT.share`
- `registry/DEFAULT.username`
- `svc/container.docker.registry`
- `svc/container.oci.registry`
- `svc/container.podman.registry`
- `svc/task.docker.registry`
- `svc/task.oci.registry`
- `svc/task.podman.registry`
- `vol/task.docker.registry`
- `vol/task.oci.registry`
- `vol/task.podman.registry`

### Removed

- `cluster/node.allowed_cidrs`
- `cluster/node.allowed_urls`
- `node/node.allowed_cidrs`
- `node/node.allowed_urls`

### Changed

- `svc/DEFAULT.restore_from`
  - description rewritten
- `svc/app.forking.environment`
  - description rewritten
- `svc/app.simple.environment`
  - description rewritten
- `svc/container.docker.environment`
  - description rewritten
- `svc/container.docker.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/container.oci.environment`
  - description rewritten
- `svc/container.oci.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/container.podman.environment`
  - description rewritten
- `svc/container.podman.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/sync.store.store`
  - description rewritten
- `svc/task.docker.environment`
  - description rewritten
- `svc/task.docker.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/task.host.environment`
  - description rewritten
- `svc/task.oci.environment`
  - description rewritten
- `svc/task.oci.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/task.podman.environment`
  - description rewritten
- `svc/task.podman.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `vol/DEFAULT.restore_from`
  - description rewritten
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/sync.store.store`
  - description rewritten
- `vol/task.docker.environment`
  - description rewritten
- `vol/task.docker.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `vol/task.host.environment`
  - description rewritten
- `vol/task.oci.environment`
  - description rewritten
- `vol/task.oci.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `vol/task.podman.environment`
  - description rewritten
- `vol/task.podman.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `vol/volume..install`
  - description rewritten

## v3.0.0-rc73


### Added

- `cluster/node.image_prefetch`
- `node/node.image_prefetch`
- `svc/app.forking.net_rules`
- `svc/app.simple.net_rules`
- `svc/container.docker.image_prefetch`
- `svc/container.docker.limit_as`
- `svc/container.docker.limit_core`
- `svc/container.docker.limit_cpu`
- `svc/container.docker.limit_data`
- `svc/container.docker.limit_fsize`
- `svc/container.docker.limit_memlock`
- `svc/container.docker.limit_nofile`
- `svc/container.docker.limit_nproc`
- `svc/container.docker.limit_rss`
- `svc/container.docker.limit_stack`
- `svc/container.docker.limit_vmem`
- `svc/container.docker.net_rules`
- `svc/container.kvm.net_rules`
- `svc/container.lxc.net_rules`
- `svc/container.oci.image_prefetch`
- `svc/container.oci.limit_as`
- `svc/container.oci.limit_core`
- `svc/container.oci.limit_cpu`
- `svc/container.oci.limit_data`
- `svc/container.oci.limit_fsize`
- `svc/container.oci.limit_memlock`
- `svc/container.oci.limit_nofile`
- `svc/container.oci.limit_nproc`
- `svc/container.oci.limit_rss`
- `svc/container.oci.limit_stack`
- `svc/container.oci.limit_vmem`
- `svc/container.oci.net_rules`
- `svc/container.podman.image_prefetch`
- `svc/container.podman.limit_as`
- `svc/container.podman.limit_core`
- `svc/container.podman.limit_cpu`
- `svc/container.podman.limit_data`
- `svc/container.podman.limit_fsize`
- `svc/container.podman.limit_memlock`
- `svc/container.podman.limit_nofile`
- `svc/container.podman.limit_nproc`
- `svc/container.podman.limit_rss`
- `svc/container.podman.limit_stack`
- `svc/container.podman.limit_vmem`
- `svc/container.podman.net_rules`
- `svc/task.docker.limit_as`
- `svc/task.docker.limit_core`
- `svc/task.docker.limit_cpu`
- `svc/task.docker.limit_data`
- `svc/task.docker.limit_fsize`
- `svc/task.docker.limit_memlock`
- `svc/task.docker.limit_nofile`
- `svc/task.docker.limit_nproc`
- `svc/task.docker.limit_rss`
- `svc/task.docker.limit_stack`
- `svc/task.docker.limit_vmem`
- `svc/task.docker.net_rules`
- `svc/task.host.net_rules`
- `svc/task.oci.limit_as`
- `svc/task.oci.limit_core`
- `svc/task.oci.limit_cpu`
- `svc/task.oci.limit_data`
- `svc/task.oci.limit_fsize`
- `svc/task.oci.limit_memlock`
- `svc/task.oci.limit_nofile`
- `svc/task.oci.limit_nproc`
- `svc/task.oci.limit_rss`
- `svc/task.oci.limit_stack`
- `svc/task.oci.limit_vmem`
- `svc/task.oci.net_rules`
- `svc/task.podman.limit_as`
- `svc/task.podman.limit_core`
- `svc/task.podman.limit_cpu`
- `svc/task.podman.limit_data`
- `svc/task.podman.limit_fsize`
- `svc/task.podman.limit_memlock`
- `svc/task.podman.limit_nofile`
- `svc/task.podman.limit_nproc`
- `svc/task.podman.limit_rss`
- `svc/task.podman.limit_stack`
- `svc/task.podman.limit_vmem`
- `svc/task.podman.net_rules`
- `vol/task.docker.limit_as`
- `vol/task.docker.limit_core`
- `vol/task.docker.limit_cpu`
- `vol/task.docker.limit_data`
- `vol/task.docker.limit_fsize`
- `vol/task.docker.limit_memlock`
- `vol/task.docker.limit_nofile`
- `vol/task.docker.limit_nproc`
- `vol/task.docker.limit_rss`
- `vol/task.docker.limit_stack`
- `vol/task.docker.limit_vmem`
- `vol/task.docker.net_rules`
- `vol/task.host.net_rules`
- `vol/task.oci.limit_as`
- `vol/task.oci.limit_core`
- `vol/task.oci.limit_cpu`
- `vol/task.oci.limit_data`
- `vol/task.oci.limit_fsize`
- `vol/task.oci.limit_memlock`
- `vol/task.oci.limit_nofile`
- `vol/task.oci.limit_nproc`
- `vol/task.oci.limit_rss`
- `vol/task.oci.limit_stack`
- `vol/task.oci.limit_vmem`
- `vol/task.oci.net_rules`
- `vol/task.podman.limit_as`
- `vol/task.podman.limit_core`
- `vol/task.podman.limit_cpu`
- `vol/task.podman.limit_data`
- `vol/task.podman.limit_fsize`
- `vol/task.podman.limit_memlock`
- `vol/task.podman.limit_nofile`
- `vol/task.podman.limit_nproc`
- `vol/task.podman.limit_rss`
- `vol/task.podman.limit_stack`
- `vol/task.podman.limit_vmem`
- `vol/task.podman.net_rules`

### Changed

- `cluster/network.bridge.dns`
  - description rewritten
- `cluster/node.load_pool_interval`
  - description rewritten
- `node/network.bridge.dns`
  - description rewritten
- `node/node.load_pool_interval`
  - description rewritten
- `node/node.prkey`
  - defaultText: Autogenerated on first use.
 -> Generated when unset, at daemon startup or by the first command needing it.

  - description rewritten
- `svc/container.docker.image`
  - description rewritten
- `svc/container.docker.rm`
  - description rewritten
- `svc/container.docker.run_args`
  - description rewritten
- `svc/container.oci.image`
  - description rewritten
- `svc/container.oci.rm`
  - description rewritten
- `svc/container.oci.run_args`
  - description rewritten
- `svc/container.podman.image`
  - description rewritten
- `svc/container.podman.rm`
  - description rewritten
- `svc/container.podman.run_args`
  - description rewritten
- `svc/ip.cni.dns_name_suffix`
  - description rewritten
- `svc/ip.docker.dev`
  - description rewritten
- `svc/ip.docker.dns_name_suffix`
  - description rewritten
- `svc/ip.docker.gateway`
  - description rewritten
- `svc/ip.docker.macaddr`
  - description rewritten
- `svc/ip.docker.name`
  - description rewritten
- `svc/ip.docker.netmask`
  - description rewritten
- `svc/ip.docker.network`
  - description rewritten
- `svc/ip.netns.dev`
  - description rewritten
- `svc/ip.netns.dns_name_suffix`
  - description rewritten
- `svc/ip.netns.gateway`
  - description rewritten
- `svc/ip.netns.macaddr`
  - description rewritten
- `svc/ip.netns.name`
  - description rewritten
- `svc/ip.netns.netmask`
  - description rewritten
- `svc/ip.netns.network`
  - description rewritten
- `svc/task.docker.rm`
  - description rewritten
- `svc/task.docker.run_args`
  - description rewritten
- `svc/task.oci.rm`
  - description rewritten
- `svc/task.oci.run_args`
  - description rewritten
- `svc/task.podman.rm`
  - description rewritten
- `svc/task.podman.run_args`
  - description rewritten
- `vol/task.docker.rm`
  - description rewritten
- `vol/task.docker.run_args`
  - description rewritten
- `vol/task.oci.rm`
  - description rewritten
- `vol/task.oci.run_args`
  - description rewritten
- `vol/task.podman.rm`
  - description rewritten
- `vol/task.podman.run_args`
  - description rewritten

## v3.0.0-rc72


### Added

- `cluster/reboot.blocking_pre`
- `cluster/reboot.pre`
- `cluster/store.plakar.access_key`
- `cluster/store.plakar.ca`
- `cluster/store.plakar.disable_tls`
- `cluster/store.plakar.host_key`
- `cluster/store.plakar.passphrase`
- `cluster/store.plakar.region`
- `cluster/store.plakar.secret_key`
- `cluster/store.plakar.ssh_private_key`
- `cluster/store.plakar.token`
- `cluster/store.plakar.url`
- `node/reboot.blocking_pre`
- `node/reboot.pre`
- `node/store.plakar.access_key`
- `node/store.plakar.ca`
- `node/store.plakar.disable_tls`
- `node/store.plakar.host_key`
- `node/store.plakar.passphrase`
- `node/store.plakar.region`
- `node/store.plakar.secret_key`
- `node/store.plakar.ssh_private_key`
- `node/store.plakar.token`
- `node/store.plakar.url`
- `sec/store.plakar.access_key`
- `sec/store.plakar.ca`
- `sec/store.plakar.disable_tls`
- `sec/store.plakar.host_key`
- `sec/store.plakar.passphrase`
- `sec/store.plakar.region`
- `sec/store.plakar.secret_key`
- `sec/store.plakar.ssh_private_key`
- `sec/store.plakar.token`
- `sec/store.plakar.url`

### Changed

- `cluster/store.tar.ssh_private_key`
  - description rewritten
- `cluster/store.type`
  - candidates: tar -> plakar, tar
  - description rewritten
- `node/store.tar.ssh_private_key`
  - description rewritten
- `node/store.type`
  - candidates: tar -> plakar, tar
  - description rewritten
- `sec/store.tar.ssh_private_key`
  - description rewritten
- `sec/store.type`
  - candidates: tar -> plakar, tar
  - description rewritten

## v3.0.0-rc71


### Added

- `cluster/network.l2_bridge.ageing_time`
- `cluster/network.l2_bridge.hairpin`
- `cluster/network.l2_bridge.mac`
- `cluster/network.l2_bridge.mcast_snooping`
- `cluster/network.l2_bridge.mtu`
- `cluster/network.l2_bridge.ports`
- `cluster/network.l2_bridge.stp`
- `cluster/network.l2_bridge.vlan`
- `cluster/network.l2_bridge.vxlan_addr`
- `cluster/network.l2_bridge.vxlan_port`
- `cluster/network.l2_bridge.vxlan_vni`
- `node/network.l2_bridge.ageing_time`
- `node/network.l2_bridge.hairpin`
- `node/network.l2_bridge.mac`
- `node/network.l2_bridge.mcast_snooping`
- `node/network.l2_bridge.mtu`
- `node/network.l2_bridge.ports`
- `node/network.l2_bridge.stp`
- `node/network.l2_bridge.vlan`
- `node/network.l2_bridge.vxlan_addr`
- `node/network.l2_bridge.vxlan_port`
- `node/network.l2_bridge.vxlan_vni`
- `svc/app.forking.capability_bounding_set`
- `svc/app.forking.no_new_privileges`
- `svc/app.forking.systemd_properties`
- `svc/app.simple.capability_bounding_set`
- `svc/app.simple.no_new_privileges`
- `svc/app.simple.systemd_properties`
- `svc/sync.btrfs.delay_snap`
- `svc/sync.btrfssnap.delay_snap`
- `svc/sync.rsync.delay_snap`
- `svc/sync.zfs.delay_snap`
- `svc/sync.zfssnap.delay_snap`
- `svc/task.host.capability_bounding_set`
- `svc/task.host.no_new_privileges`
- `svc/task.host.systemd_properties`
- `vol/sync.btrfs.delay_snap`
- `vol/sync.btrfssnap.delay_snap`
- `vol/sync.rsync.delay_snap`
- `vol/sync.zfs.delay_snap`
- `vol/sync.zfssnap.delay_snap`
- `vol/task.host.capability_bounding_set`
- `vol/task.host.no_new_privileges`
- `vol/task.host.systemd_properties`

### Changed

- `cluster/network.bridge.dev`
  - types: bridge, routed_bridge -> bridge, l2_bridge, routed_bridge
- `cluster/network.routed_bridge.gateway`
  - description rewritten
- `cluster/network.type`
  - candidates: bridge, lan, routed_bridge -> bridge, l2_bridge, lan, routed_bridge
  - description rewritten
- `node/network.bridge.dev`
  - types: bridge, routed_bridge -> bridge, l2_bridge, routed_bridge
- `node/network.routed_bridge.gateway`
  - description rewritten
- `node/network.type`
  - candidates: bridge, lan, routed_bridge -> bridge, l2_bridge, lan, routed_bridge
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/sync.btrfssnap.subvol`
  - description rewritten
- `svc/sync.rsync.snap`
  - description rewritten
- `svc/sync.zfssnap.dataset`
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `usr/DEFAULT.grant`
  - description rewritten
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/sync.btrfssnap.subvol`
  - description rewritten
- `vol/sync.rsync.snap`
  - description rewritten
- `vol/sync.zfssnap.dataset`
  - description rewritten
- `vol/volume..install`
  - description rewritten

## v3.0.0-rc70

No keyword changed.

## v3.0.0-rc68


### Added

- `svc/container.docker.apparmor_profile`
- `svc/container.oci.apparmor_profile`
- `svc/container.podman.apparmor_profile`
- `svc/ip.cni.publish`
- `svc/ip.docker.publish`
- `svc/ip.netns.publish`

### Changed

- `svc/container.docker.netns`
  - description rewritten
- `svc/container.oci.netns`
  - description rewritten
- `svc/container.podman.netns`
  - description rewritten
- `svc/ip.cni.expose`
  - description rewritten
- `svc/ip.docker.expose`
  - description rewritten
- `svc/ip.host.expose`
  - description rewritten
- `svc/ip.netns.expose`
  - description rewritten

## v3.0.0-rc67

No keyword changed.

## v3.0.0-rc66

No keyword changed.

## v3.0.0-rc64


### Added

- `cluster/array.freenas.api`
- `cluster/array.freenas.password`
- `cluster/array.freenas.username`
- `cluster/array.hoc.name`
- `cluster/array.hp3par.username`
- `cluster/array.symmetrix.password`
- `cluster/pool.drbd.fs_type`
- `cluster/pool.hoc.compression`
- `cluster/pool.hoc.dedup`
- `node/array.freenas.api`
- `node/array.freenas.password`
- `node/array.freenas.username`
- `node/array.hoc.name`
- `node/array.hp3par.username`
- `node/array.symmetrix.password`
- `node/pool.drbd.fs_type`
- `node/pool.hoc.compression`
- `node/pool.hoc.dedup`

### Removed

- `cluster/array.centera.java_bin`
- `cluster/array.centera.jcass_dir`
- `cluster/array.centera.password`
- `cluster/array.centera.server`
- `cluster/array.centera.username`
- `cluster/array.dorado.api`
- `cluster/array.dorado.name`
- `cluster/array.dorado.timeout`
- `cluster/array.emcvnx.method`
- `cluster/array.emcvnx.password`
- `cluster/array.emcvnx.scope`
- `cluster/array.emcvnx.spa`
- `cluster/array.emcvnx.spb`
- `cluster/array.emcvnx.username`
- `cluster/array.eva.bin`
- `cluster/array.eva.manager`
- `cluster/array.ibmds.hmc1`
- `cluster/array.ibmds.hmc2`
- `cluster/array.ibmsvc.key`
- `cluster/array.nexenta.port`
- `cluster/pool.dorado.array`
- `cluster/pool.dorado.compression`
- `cluster/pool.dorado.dedup`
- `cluster/pool.dorado.diskgroup`
- `cluster/pool.dorado.fs_type`
- `cluster/pool.dorado.hypermetrodomain`
- `node/array.centera.java_bin`
- `node/array.centera.jcass_dir`
- `node/array.centera.password`
- `node/array.centera.server`
- `node/array.centera.username`
- `node/array.dorado.api`
- `node/array.dorado.name`
- `node/array.dorado.timeout`
- `node/array.emcvnx.method`
- `node/array.emcvnx.password`
- `node/array.emcvnx.scope`
- `node/array.emcvnx.spa`
- `node/array.emcvnx.spb`
- `node/array.emcvnx.username`
- `node/array.eva.bin`
- `node/array.eva.manager`
- `node/array.ibmds.hmc1`
- `node/array.ibmds.hmc2`
- `node/array.ibmsvc.key`
- `node/array.nexenta.port`
- `node/pool.dorado.array`
- `node/pool.dorado.compression`
- `node/pool.dorado.dedup`
- `node/pool.dorado.diskgroup`
- `node/pool.dorado.fs_type`
- `node/pool.dorado.hypermetrodomain`

### Changed

- `cluster/array.freenas.timeout`
  - types: dorado, freenas, hoc, truenas -> freenas, hoc, truenas
- `cluster/array.hp3par.manager`
  - description rewritten
- `cluster/array.hp3par.method`
  - candidates: cli, proxy, ssh -> cli, ssh
  - description rewritten
- `cluster/array.type`
  - candidates: centera, dorado, emcvnx, eva, freenas, hds, hoc, hp3par, ibmds, ibmsvc, netapp, nexenta, symmetrix, truenas, vioserver, xtremio -> freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio
- `cluster/collector.timeout`
  - default: 5s -> 10s
- `cluster/hb.disk.dev`
  - description rewritten
- `cluster/hb.multicast.addr`
  - description rewritten
- `cluster/hb.multicast.intf`
  - description rewritten
- `cluster/hb.unicast.addr`
  - description rewritten
- `cluster/pool.freenas.array`
  - types: dorado, freenas, hoc, pure, symmetrix, truenas -> freenas, hoc, pure, symmetrix, truenas
- `cluster/pool.freenas.diskgroup`
  - types: dorado, freenas, hoc, pure, truenas -> freenas, hoc, pure, truenas
- `cluster/pool.type`
  - candidates: directory, dorado, drbd, freenas, hoc, loop, pure, rados, share, shm, symmetrix, truenas, vg, virtual, zpool -> directory, drbd, freenas, hoc, loop, pure, rados, share, shm, symmetrix, truenas, vg, virtual, zpool
- `node/array.freenas.timeout`
  - types: dorado, freenas, hoc, truenas -> freenas, hoc, truenas
- `node/array.hp3par.manager`
  - description rewritten
- `node/array.hp3par.method`
  - candidates: cli, proxy, ssh -> cli, ssh
  - description rewritten
- `node/array.type`
  - candidates: centera, dorado, emcvnx, eva, freenas, hds, hoc, hp3par, ibmds, ibmsvc, netapp, nexenta, symmetrix, truenas, vioserver, xtremio -> freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio
- `node/collector.timeout`
  - default: 5s -> 10s
- `node/hb.disk.dev`
  - description rewritten
- `node/hb.multicast.addr`
  - description rewritten
- `node/hb.multicast.intf`
  - description rewritten
- `node/hb.unicast.addr`
  - description rewritten
- `node/pool.freenas.array`
  - types: dorado, freenas, hoc, pure, symmetrix, truenas -> freenas, hoc, pure, symmetrix, truenas
- `node/pool.freenas.diskgroup`
  - types: dorado, freenas, hoc, pure, truenas -> freenas, hoc, pure, truenas
- `node/pool.type`
  - candidates: directory, dorado, drbd, freenas, hoc, loop, pure, rados, share, shm, symmetrix, truenas, vg, virtual, zpool -> directory, drbd, freenas, hoc, loop, pure, rados, share, shm, symmetrix, truenas, vg, virtual, zpool
- `svc/DEFAULT.pg_mem_limit`
  - description rewritten
- `svc/container.docker.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/container.docker.netns`
  - candidates: unset -> , host, none
- `svc/container.docker.pidns`
  - candidates: unset -> , host
- `svc/container.kvm.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/container.lxc.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/container.oci.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/container.oci.netns`
  - candidates: unset -> , host, none
- `svc/container.oci.pidns`
  - candidates: unset -> , host
- `svc/container.podman.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/container.podman.netns`
  - candidates: unset -> , host, none
- `svc/container.podman.pidns`
  - candidates: unset -> , host
- `svc/container.vbox.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.crypt.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.disk.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.drbd.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.hp3par.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.loop.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.lv.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.lvm.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.md.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.rados.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.raw.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.vg.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.zpool.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.zvol.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/fs.9pfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.9pfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.9pfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.9pfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.afs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.afs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.afs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.afs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bind.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bind.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bind.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bind.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.btrfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.btrfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.btrfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.btrfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cephfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cephfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cephfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cephfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cifs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cifs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cifs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cifs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.directory.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.directory.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.directory.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.directory.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext3.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext3.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext3.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext3.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.f2fs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.f2fs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.f2fs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.f2fs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.glusterfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.glusterfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.glusterfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.glusterfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfsplus.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfsplus.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfsplus.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfsplus.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.lofs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.lofs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.lofs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.lofs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.logfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.logfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.logfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.logfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.minix.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.minix.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.minix.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.minix.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.msdos.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.msdos.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.msdos.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.msdos.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ncpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ncpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ncpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ncpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nilfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nilfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nilfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nilfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.none.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.none.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.none.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.none.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ntfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ntfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ntfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ntfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.qnx4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.qnx4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.qnx4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.qnx4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.rpc_pipefs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.rpc_pipefs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.rpc_pipefs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.rpc_pipefs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.sgcp_nfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.sgcp_nfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.sgcp_nfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.sgcp_nfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.smbfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.smbfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.smbfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.smbfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tmpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tmpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tmpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tmpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tux3.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tux3.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tux3.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tux3.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.umsdos.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.umsdos.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.umsdos.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.umsdos.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vfat.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vfat.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vfat.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vfat.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vxfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vxfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vxfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vxfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xia.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xia.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xia.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xia.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.zfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.zfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.zfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.zfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/ip.docker.alias`
  - deprecated: unset -> v3.0.0-rc62
- `svc/ip.docker.mode`
  - description rewritten
- `svc/ip.host.gateway`
  - deprecated: unset -> v3.0.0-rc62
- `svc/ip.netns.alias`
  - deprecated: unset -> v3.0.0-rc62
- `svc/ip.netns.mode`
  - description rewritten
- `svc/task.docker.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/task.docker.netns`
  - candidates: unset -> , host, none
- `svc/task.docker.pidns`
  - candidates: unset -> , host
- `svc/task.oci.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/task.oci.netns`
  - candidates: unset -> , host, none
- `svc/task.oci.pidns`
  - candidates: unset -> , host
- `svc/task.podman.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/task.podman.netns`
  - candidates: unset -> , host, none
- `svc/task.podman.pidns`
  - candidates: unset -> , host
- `svc/volume..configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/volume..directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/volume..secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/volume..signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/DEFAULT.pg_mem_limit`
  - description rewritten
- `vol/disk.crypt.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.disk.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.drbd.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.hp3par.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.loop.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.lv.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.lvm.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.md.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.rados.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.raw.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.vg.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.zpool.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.zvol.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/fs.9pfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.9pfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.9pfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.9pfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.afs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.afs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.afs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.afs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bind.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bind.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bind.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bind.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.btrfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.btrfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.btrfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.btrfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cephfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cephfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cephfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cephfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cifs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cifs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cifs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cifs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.directory.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.directory.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.directory.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.directory.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext3.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext3.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext3.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext3.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.f2fs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.f2fs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.f2fs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.f2fs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.glusterfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.glusterfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.glusterfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.glusterfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfsplus.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfsplus.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfsplus.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfsplus.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.lofs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.lofs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.lofs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.lofs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.logfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.logfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.logfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.logfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.minix.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.minix.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.minix.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.minix.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.msdos.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.msdos.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.msdos.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.msdos.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ncpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ncpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ncpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ncpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nilfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nilfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nilfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nilfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.none.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.none.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.none.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.none.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ntfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ntfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ntfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ntfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.qnx4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.qnx4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.qnx4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.qnx4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.rpc_pipefs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.rpc_pipefs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.rpc_pipefs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.rpc_pipefs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.sgcp_nfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.sgcp_nfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.sgcp_nfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.sgcp_nfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.smbfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.smbfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.smbfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.smbfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tmpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tmpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tmpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tmpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tux3.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tux3.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tux3.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tux3.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.umsdos.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.umsdos.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.umsdos.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.umsdos.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vfat.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vfat.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vfat.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vfat.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vxfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vxfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vxfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vxfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xia.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xia.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xia.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xia.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.zfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.zfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.zfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.zfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/task.docker.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `vol/task.docker.netns`
  - candidates: unset -> , host, none
- `vol/task.docker.pidns`
  - candidates: unset -> , host
- `vol/task.oci.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `vol/task.oci.netns`
  - candidates: unset -> , host, none
- `vol/task.oci.pidns`
  - candidates: unset -> , host
- `vol/task.podman.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `vol/task.podman.netns`
  - candidates: unset -> , host, none
- `vol/task.podman.pidns`
  - candidates: unset -> , host
- `vol/volume..configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/volume..directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/volume..secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/volume..signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install

## v3.0.0-rc62


### Changed

- `cluster/collector.speaker_grace_period`
  - since: v3.0.0-rc60 -> v3.0.0-rc61
- `cluster/node.load_pool_interval`
  - since: v3.0.0-rc60 -> v3.0.0-rc61
- `node/collector.speaker_grace_period`
  - since: v3.0.0-rc60 -> v3.0.0-rc61
- `node/node.load_pool_interval`
  - since: v3.0.0-rc60 -> v3.0.0-rc61

## v3.0.0-rc61


### Added

- `cluster/collector.speaker_grace_period`
- `cluster/node.load_pool_interval`
- `node/collector.speaker_grace_period`
- `node/node.load_pool_interval`
- `svc/disk.crypt.iter_time`
- `svc/disk.crypt.pbkdf`
- `svc/disk.crypt.pbkdf_memory`
- `svc/disk.crypt.pbkdf_parallel`
- `vol/disk.crypt.iter_time`
- `vol/disk.crypt.pbkdf`
- `vol/disk.crypt.pbkdf_memory`
- `vol/disk.crypt.pbkdf_parallel`

### Changed

- `svc/disk.crypt.manage_passphrase`
  - description rewritten
- `vol/disk.crypt.manage_passphrase`
  - description rewritten

## v3.0.0-rc59


### Added

- `cluster/node.max_install_size`
- `node/node.max_install_size`

### Changed

- `cluster/node.allowed_urls`
  - description rewritten
- `node/node.allowed_urls`
  - description rewritten
- `svc/DEFAULT.type`
  - inherit: leaf2head -> leaf
- `svc/app.forking.environment`
  - description rewritten
- `svc/app.simple.environment`
  - description rewritten
- `svc/container.docker.environment`
  - description rewritten
- `svc/container.lxc.create_environment`
  - description rewritten
- `svc/container.oci.environment`
  - description rewritten
- `svc/container.podman.environment`
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/task.docker.environment`
  - description rewritten
- `svc/task.host.environment`
  - description rewritten
- `svc/task.oci.environment`
  - description rewritten
- `svc/task.podman.environment`
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `vol/DEFAULT.type`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/task.docker.environment`
  - description rewritten
- `vol/task.host.environment`
  - description rewritten
- `vol/task.oci.environment`
  - description rewritten
- `vol/task.podman.environment`
  - description rewritten
- `vol/volume..install`
  - description rewritten

## v3.0.0-rc58


### Added

- `svc/task.acme.blocking_post_stop`
- `svc/task.acme.blocking_pre_stop`
- `svc/task.acme.post_stop`
- `svc/task.acme.pre_stop`
- `svc/task.acme.stop_requires`
- `svc/task.host.blocking_post_stop`
- `svc/task.host.blocking_pre_stop`
- `svc/task.host.post_stop`
- `svc/task.host.pre_stop`
- `svc/task.host.stop_requires`
- `vol/task.host.blocking_post_stop`
- `vol/task.host.blocking_pre_stop`
- `vol/task.host.post_stop`
- `vol/task.host.pre_stop`
- `vol/task.host.stop_requires`

### Removed

- `svc/container.oci.rootless_group`
- `svc/container.oci.rootless_user`
- `svc/task.oci.rootless_group`
- `svc/task.oci.rootless_user`
- `vol/task.oci.rootless_group`
- `vol/task.oci.rootless_user`

### Changed

- `cluster/collector.timeout`
  - description rewritten
- `cluster/node.branch`
  - description rewritten
- `cluster/node.collector_timeout`
  - description rewritten
- `cluster/node.dbcompliance`
  - defaultText: Same protocol, server and port as `dbopensvc`, but with a different path.
 -> unset
  - deprecated: unset -> v3.0.0-rc58
  - description rewritten
- `cluster/node.dbopensvc`
  - deprecated: unset -> v3.0.0-rc58
  - replacedBy: unset -> collector.url
  - description rewritten
- `cluster/node.repo`
  - description rewritten
- `cluster/node.repopkg`
  - description rewritten
- `node/collector.timeout`
  - description rewritten
- `node/node.branch`
  - description rewritten
- `node/node.collector_timeout`
  - description rewritten
- `node/node.dbcompliance`
  - defaultText: Same protocol, server and port as `dbopensvc`, but with a different path.
 -> unset
  - deprecated: unset -> v3.0.0-rc58
  - description rewritten
- `node/node.dbopensvc`
  - deprecated: unset -> v3.0.0-rc58
  - replacedBy: unset -> collector.url
  - description rewritten
- `node/node.oci`
  - candidates: unset -> docker, podman
  - description rewritten
- `node/node.repo`
  - description rewritten
- `node/node.repopkg`
  - description rewritten
- `svc/DEFAULT.disable`
  - description rewritten
- `svc/app.forking.disable`
  - description rewritten
- `svc/app.simple.disable`
  - description rewritten
- `svc/container.docker.disable`
  - description rewritten
- `svc/container.docker.netns`
  - description rewritten
- `svc/container.kvm.disable`
  - description rewritten
- `svc/container.lxc.disable`
  - description rewritten
- `svc/container.oci.disable`
  - description rewritten
- `svc/container.oci.netns`
  - description rewritten
- `svc/container.oci.userns`
  - description rewritten
- `svc/container.podman.disable`
  - description rewritten
- `svc/container.podman.netns`
  - description rewritten
- `svc/container.vbox.disable`
  - description rewritten
- `svc/disk.crypt.disable`
  - description rewritten
- `svc/disk.disk.disable`
  - description rewritten
- `svc/disk.drbd.disable`
  - description rewritten
- `svc/disk.hp3par.disable`
  - description rewritten
- `svc/disk.loop.disable`
  - description rewritten
- `svc/disk.lv.disable`
  - description rewritten
- `svc/disk.lvm.disable`
  - description rewritten
- `svc/disk.md.disable`
  - description rewritten
- `svc/disk.rados.disable`
  - description rewritten
- `svc/disk.raw.disable`
  - description rewritten
- `svc/disk.sgcp_nfs_cg.disable`
  - description rewritten
- `svc/disk.vg.disable`
  - description rewritten
- `svc/disk.xp8.disable`
  - description rewritten
- `svc/disk.zpool.disable`
  - description rewritten
- `svc/disk.zvol.disable`
  - description rewritten
- `svc/fs.9pfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.9pfs.disable`
  - description rewritten
- `svc/fs.9pfs.group`
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.9pfs.user`
  - description rewritten
- `svc/fs.afs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.afs.disable`
  - description rewritten
- `svc/fs.afs.group`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.afs.user`
  - description rewritten
- `svc/fs.bfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.bfs.disable`
  - description rewritten
- `svc/fs.bfs.group`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bfs.user`
  - description rewritten
- `svc/fs.bind.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.bind.disable`
  - description rewritten
- `svc/fs.bind.group`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.bind.user`
  - description rewritten
- `svc/fs.btrfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.btrfs.disable`
  - description rewritten
- `svc/fs.btrfs.group`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.btrfs.user`
  - description rewritten
- `svc/fs.cephfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.cephfs.disable`
  - description rewritten
- `svc/fs.cephfs.group`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cephfs.user`
  - description rewritten
- `svc/fs.cifs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.cifs.disable`
  - description rewritten
- `svc/fs.cifs.group`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.cifs.user`
  - description rewritten
- `svc/fs.directory.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.directory.disable`
  - description rewritten
- `svc/fs.directory.group`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.directory.user`
  - description rewritten
- `svc/fs.ext2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ext2.disable`
  - description rewritten
- `svc/fs.ext2.group`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext2.user`
  - description rewritten
- `svc/fs.ext3.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ext3.disable`
  - description rewritten
- `svc/fs.ext3.group`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext3.user`
  - description rewritten
- `svc/fs.ext4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ext4.disable`
  - description rewritten
- `svc/fs.ext4.group`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.ext4.user`
  - description rewritten
- `svc/fs.f2fs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.f2fs.disable`
  - description rewritten
- `svc/fs.f2fs.group`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.f2fs.user`
  - description rewritten
- `svc/fs.flag.disable`
  - description rewritten
- `svc/fs.gfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.gfs.disable`
  - description rewritten
- `svc/fs.gfs.group`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs.user`
  - description rewritten
- `svc/fs.gfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.gfs2.disable`
  - description rewritten
- `svc/fs.gfs2.group`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.gfs2.user`
  - description rewritten
- `svc/fs.glusterfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.glusterfs.disable`
  - description rewritten
- `svc/fs.glusterfs.group`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.glusterfs.user`
  - description rewritten
- `svc/fs.gpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.gpfs.disable`
  - description rewritten
- `svc/fs.gpfs.group`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.gpfs.user`
  - description rewritten
- `svc/fs.hfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.hfs.disable`
  - description rewritten
- `svc/fs.hfs.group`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfs.user`
  - description rewritten
- `svc/fs.hfsplus.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.hfsplus.disable`
  - description rewritten
- `svc/fs.hfsplus.group`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hfsplus.user`
  - description rewritten
- `svc/fs.hpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.hpfs.disable`
  - description rewritten
- `svc/fs.hpfs.group`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.hpfs.user`
  - description rewritten
- `svc/fs.jffs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.jffs.disable`
  - description rewritten
- `svc/fs.jffs.group`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs.user`
  - description rewritten
- `svc/fs.jffs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.jffs2.disable`
  - description rewritten
- `svc/fs.jffs2.group`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jffs2.user`
  - description rewritten
- `svc/fs.jfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.jfs.disable`
  - description rewritten
- `svc/fs.jfs.group`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs.user`
  - description rewritten
- `svc/fs.jfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.jfs2.disable`
  - description rewritten
- `svc/fs.jfs2.group`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.jfs2.user`
  - description rewritten
- `svc/fs.lofs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.lofs.disable`
  - description rewritten
- `svc/fs.lofs.group`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.lofs.user`
  - description rewritten
- `svc/fs.logfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.logfs.disable`
  - description rewritten
- `svc/fs.logfs.group`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.logfs.user`
  - description rewritten
- `svc/fs.minix.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.minix.disable`
  - description rewritten
- `svc/fs.minix.group`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.minix.user`
  - description rewritten
- `svc/fs.msdos.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.msdos.disable`
  - description rewritten
- `svc/fs.msdos.group`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.msdos.user`
  - description rewritten
- `svc/fs.ncpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ncpfs.disable`
  - description rewritten
- `svc/fs.ncpfs.group`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.ncpfs.user`
  - description rewritten
- `svc/fs.nfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.nfs.disable`
  - description rewritten
- `svc/fs.nfs.group`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs.user`
  - description rewritten
- `svc/fs.nfs4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.nfs4.disable`
  - description rewritten
- `svc/fs.nfs4.group`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nfs4.user`
  - description rewritten
- `svc/fs.nilfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.nilfs.disable`
  - description rewritten
- `svc/fs.nilfs.group`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.nilfs.user`
  - description rewritten
- `svc/fs.none.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.none.disable`
  - description rewritten
- `svc/fs.none.group`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.none.user`
  - description rewritten
- `svc/fs.ntfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ntfs.disable`
  - description rewritten
- `svc/fs.ntfs.group`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ntfs.user`
  - description rewritten
- `svc/fs.ocfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ocfs.disable`
  - description rewritten
- `svc/fs.ocfs.group`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs.user`
  - description rewritten
- `svc/fs.ocfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ocfs2.disable`
  - description rewritten
- `svc/fs.ocfs2.group`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.ocfs2.user`
  - description rewritten
- `svc/fs.qnx4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.qnx4.disable`
  - description rewritten
- `svc/fs.qnx4.group`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.qnx4.user`
  - description rewritten
- `svc/fs.reiserfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.reiserfs.disable`
  - description rewritten
- `svc/fs.reiserfs.group`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs.user`
  - description rewritten
- `svc/fs.reiserfs4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.reiserfs4.disable`
  - description rewritten
- `svc/fs.reiserfs4.group`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.reiserfs4.user`
  - description rewritten
- `svc/fs.rpc_pipefs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.rpc_pipefs.disable`
  - description rewritten
- `svc/fs.rpc_pipefs.group`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.rpc_pipefs.user`
  - description rewritten
- `svc/fs.sgcp_nfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.sgcp_nfs.disable`
  - description rewritten
- `svc/fs.sgcp_nfs.group`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.user`
  - description rewritten
- `svc/fs.smbfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.smbfs.disable`
  - description rewritten
- `svc/fs.smbfs.group`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.smbfs.user`
  - description rewritten
- `svc/fs.tmpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.tmpfs.disable`
  - description rewritten
- `svc/fs.tmpfs.group`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tmpfs.user`
  - description rewritten
- `svc/fs.tux3.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.tux3.disable`
  - description rewritten
- `svc/fs.tux3.group`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.tux3.user`
  - description rewritten
- `svc/fs.ufs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ufs.disable`
  - description rewritten
- `svc/fs.ufs.group`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs.user`
  - description rewritten
- `svc/fs.ufs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ufs2.disable`
  - description rewritten
- `svc/fs.ufs2.group`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.ufs2.user`
  - description rewritten
- `svc/fs.umsdos.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.umsdos.disable`
  - description rewritten
- `svc/fs.umsdos.group`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.umsdos.user`
  - description rewritten
- `svc/fs.vfat.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.vfat.disable`
  - description rewritten
- `svc/fs.vfat.group`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vfat.user`
  - description rewritten
- `svc/fs.vxfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.vxfs.disable`
  - description rewritten
- `svc/fs.vxfs.group`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.vxfs.user`
  - description rewritten
- `svc/fs.xfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.xfs.disable`
  - description rewritten
- `svc/fs.xfs.group`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xfs.user`
  - description rewritten
- `svc/fs.xia.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.xia.disable`
  - description rewritten
- `svc/fs.xia.group`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.xia.user`
  - description rewritten
- `svc/fs.zfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.zfs.disable`
  - description rewritten
- `svc/fs.zfs.group`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/fs.zfs.user`
  - description rewritten
- `svc/ip.cni.disable`
  - description rewritten
- `svc/ip.docker.disable`
  - description rewritten
- `svc/ip.host.disable`
  - description rewritten
- `svc/ip.netns.disable`
  - description rewritten
- `svc/ip.route.disable`
  - description rewritten
- `svc/ip.rule.disable`
  - description rewritten
- `svc/ip.sgcp_dnsalias.disable`
  - description rewritten
- `svc/share.nfs.disable`
  - description rewritten
- `svc/sync.btrfs.disable`
  - description rewritten
- `svc/sync.btrfssnap.disable`
  - description rewritten
- `svc/sync.rsync.disable`
  - description rewritten
- `svc/sync.store.disable`
  - description rewritten
- `svc/sync.symsnapvx.disable`
  - description rewritten
- `svc/sync.symsrdfs.disable`
  - description rewritten
- `svc/sync.zfs.disable`
  - description rewritten
- `svc/sync.zfssnap.disable`
  - description rewritten
- `svc/task.acme.disable`
  - description rewritten
- `svc/task.docker.disable`
  - description rewritten
- `svc/task.host.disable`
  - description rewritten
- `svc/task.oci.disable`
  - description rewritten
- `svc/task.oci.userns`
  - description rewritten
- `svc/task.podman.disable`
  - description rewritten
- `svc/volume..dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/volume..disable`
  - description rewritten
- `svc/volume..group`
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `svc/volume..user`
  - description rewritten
- `usr/DEFAULT.grant`
  - description rewritten
- `vol/DEFAULT.disable`
  - description rewritten
- `vol/disk.crypt.disable`
  - description rewritten
- `vol/disk.disk.disable`
  - description rewritten
- `vol/disk.drbd.disable`
  - description rewritten
- `vol/disk.hp3par.disable`
  - description rewritten
- `vol/disk.loop.disable`
  - description rewritten
- `vol/disk.lv.disable`
  - description rewritten
- `vol/disk.lvm.disable`
  - description rewritten
- `vol/disk.md.disable`
  - description rewritten
- `vol/disk.rados.disable`
  - description rewritten
- `vol/disk.raw.disable`
  - description rewritten
- `vol/disk.sgcp_nfs_cg.disable`
  - description rewritten
- `vol/disk.vg.disable`
  - description rewritten
- `vol/disk.xp8.disable`
  - description rewritten
- `vol/disk.zpool.disable`
  - description rewritten
- `vol/disk.zvol.disable`
  - description rewritten
- `vol/fs.9pfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.9pfs.disable`
  - description rewritten
- `vol/fs.9pfs.group`
  - description rewritten
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.9pfs.user`
  - description rewritten
- `vol/fs.afs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.afs.disable`
  - description rewritten
- `vol/fs.afs.group`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.afs.user`
  - description rewritten
- `vol/fs.bfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.bfs.disable`
  - description rewritten
- `vol/fs.bfs.group`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bfs.user`
  - description rewritten
- `vol/fs.bind.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.bind.disable`
  - description rewritten
- `vol/fs.bind.group`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.bind.user`
  - description rewritten
- `vol/fs.btrfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.btrfs.disable`
  - description rewritten
- `vol/fs.btrfs.group`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.btrfs.user`
  - description rewritten
- `vol/fs.cephfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.cephfs.disable`
  - description rewritten
- `vol/fs.cephfs.group`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cephfs.user`
  - description rewritten
- `vol/fs.cifs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.cifs.disable`
  - description rewritten
- `vol/fs.cifs.group`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.cifs.user`
  - description rewritten
- `vol/fs.directory.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.directory.disable`
  - description rewritten
- `vol/fs.directory.group`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.directory.user`
  - description rewritten
- `vol/fs.ext2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ext2.disable`
  - description rewritten
- `vol/fs.ext2.group`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext2.user`
  - description rewritten
- `vol/fs.ext3.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ext3.disable`
  - description rewritten
- `vol/fs.ext3.group`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext3.user`
  - description rewritten
- `vol/fs.ext4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ext4.disable`
  - description rewritten
- `vol/fs.ext4.group`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.ext4.user`
  - description rewritten
- `vol/fs.f2fs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.f2fs.disable`
  - description rewritten
- `vol/fs.f2fs.group`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.f2fs.user`
  - description rewritten
- `vol/fs.flag.disable`
  - description rewritten
- `vol/fs.gfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.gfs.disable`
  - description rewritten
- `vol/fs.gfs.group`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs.user`
  - description rewritten
- `vol/fs.gfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.gfs2.disable`
  - description rewritten
- `vol/fs.gfs2.group`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.gfs2.user`
  - description rewritten
- `vol/fs.glusterfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.glusterfs.disable`
  - description rewritten
- `vol/fs.glusterfs.group`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.glusterfs.user`
  - description rewritten
- `vol/fs.gpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.gpfs.disable`
  - description rewritten
- `vol/fs.gpfs.group`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.gpfs.user`
  - description rewritten
- `vol/fs.hfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.hfs.disable`
  - description rewritten
- `vol/fs.hfs.group`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfs.user`
  - description rewritten
- `vol/fs.hfsplus.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.hfsplus.disable`
  - description rewritten
- `vol/fs.hfsplus.group`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hfsplus.user`
  - description rewritten
- `vol/fs.hpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.hpfs.disable`
  - description rewritten
- `vol/fs.hpfs.group`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.hpfs.user`
  - description rewritten
- `vol/fs.jffs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.jffs.disable`
  - description rewritten
- `vol/fs.jffs.group`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs.user`
  - description rewritten
- `vol/fs.jffs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.jffs2.disable`
  - description rewritten
- `vol/fs.jffs2.group`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jffs2.user`
  - description rewritten
- `vol/fs.jfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.jfs.disable`
  - description rewritten
- `vol/fs.jfs.group`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs.user`
  - description rewritten
- `vol/fs.jfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.jfs2.disable`
  - description rewritten
- `vol/fs.jfs2.group`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.jfs2.user`
  - description rewritten
- `vol/fs.lofs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.lofs.disable`
  - description rewritten
- `vol/fs.lofs.group`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.lofs.user`
  - description rewritten
- `vol/fs.logfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.logfs.disable`
  - description rewritten
- `vol/fs.logfs.group`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.logfs.user`
  - description rewritten
- `vol/fs.minix.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.minix.disable`
  - description rewritten
- `vol/fs.minix.group`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.minix.user`
  - description rewritten
- `vol/fs.msdos.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.msdos.disable`
  - description rewritten
- `vol/fs.msdos.group`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.msdos.user`
  - description rewritten
- `vol/fs.ncpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ncpfs.disable`
  - description rewritten
- `vol/fs.ncpfs.group`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.ncpfs.user`
  - description rewritten
- `vol/fs.nfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.nfs.disable`
  - description rewritten
- `vol/fs.nfs.group`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs.user`
  - description rewritten
- `vol/fs.nfs4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.nfs4.disable`
  - description rewritten
- `vol/fs.nfs4.group`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nfs4.user`
  - description rewritten
- `vol/fs.nilfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.nilfs.disable`
  - description rewritten
- `vol/fs.nilfs.group`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.nilfs.user`
  - description rewritten
- `vol/fs.none.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.none.disable`
  - description rewritten
- `vol/fs.none.group`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.none.user`
  - description rewritten
- `vol/fs.ntfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ntfs.disable`
  - description rewritten
- `vol/fs.ntfs.group`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ntfs.user`
  - description rewritten
- `vol/fs.ocfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ocfs.disable`
  - description rewritten
- `vol/fs.ocfs.group`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs.user`
  - description rewritten
- `vol/fs.ocfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ocfs2.disable`
  - description rewritten
- `vol/fs.ocfs2.group`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.ocfs2.user`
  - description rewritten
- `vol/fs.qnx4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.qnx4.disable`
  - description rewritten
- `vol/fs.qnx4.group`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.qnx4.user`
  - description rewritten
- `vol/fs.reiserfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.reiserfs.disable`
  - description rewritten
- `vol/fs.reiserfs.group`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs.user`
  - description rewritten
- `vol/fs.reiserfs4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.reiserfs4.disable`
  - description rewritten
- `vol/fs.reiserfs4.group`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.reiserfs4.user`
  - description rewritten
- `vol/fs.rpc_pipefs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.rpc_pipefs.disable`
  - description rewritten
- `vol/fs.rpc_pipefs.group`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.rpc_pipefs.user`
  - description rewritten
- `vol/fs.sgcp_nfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.sgcp_nfs.disable`
  - description rewritten
- `vol/fs.sgcp_nfs.group`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.user`
  - description rewritten
- `vol/fs.smbfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.smbfs.disable`
  - description rewritten
- `vol/fs.smbfs.group`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.smbfs.user`
  - description rewritten
- `vol/fs.tmpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.tmpfs.disable`
  - description rewritten
- `vol/fs.tmpfs.group`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tmpfs.user`
  - description rewritten
- `vol/fs.tux3.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.tux3.disable`
  - description rewritten
- `vol/fs.tux3.group`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.tux3.user`
  - description rewritten
- `vol/fs.ufs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ufs.disable`
  - description rewritten
- `vol/fs.ufs.group`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs.user`
  - description rewritten
- `vol/fs.ufs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ufs2.disable`
  - description rewritten
- `vol/fs.ufs2.group`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.ufs2.user`
  - description rewritten
- `vol/fs.umsdos.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.umsdos.disable`
  - description rewritten
- `vol/fs.umsdos.group`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.umsdos.user`
  - description rewritten
- `vol/fs.vfat.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.vfat.disable`
  - description rewritten
- `vol/fs.vfat.group`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vfat.user`
  - description rewritten
- `vol/fs.vxfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.vxfs.disable`
  - description rewritten
- `vol/fs.vxfs.group`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.vxfs.user`
  - description rewritten
- `vol/fs.xfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.xfs.disable`
  - description rewritten
- `vol/fs.xfs.group`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xfs.user`
  - description rewritten
- `vol/fs.xia.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.xia.disable`
  - description rewritten
- `vol/fs.xia.group`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.xia.user`
  - description rewritten
- `vol/fs.zfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.zfs.disable`
  - description rewritten
- `vol/fs.zfs.group`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/fs.zfs.user`
  - description rewritten
- `vol/ip.sgcp_dnsalias.disable`
  - description rewritten
- `vol/share.nfs.disable`
  - description rewritten
- `vol/sync.btrfs.disable`
  - description rewritten
- `vol/sync.btrfssnap.disable`
  - description rewritten
- `vol/sync.rsync.disable`
  - description rewritten
- `vol/sync.store.disable`
  - description rewritten
- `vol/sync.symsnapvx.disable`
  - description rewritten
- `vol/sync.symsrdfs.disable`
  - description rewritten
- `vol/sync.zfs.disable`
  - description rewritten
- `vol/sync.zfssnap.disable`
  - description rewritten
- `vol/task.docker.disable`
  - description rewritten
- `vol/task.host.disable`
  - description rewritten
- `vol/task.oci.disable`
  - description rewritten
- `vol/task.oci.userns`
  - description rewritten
- `vol/task.podman.disable`
  - description rewritten
- `vol/volume..dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/volume..disable`
  - description rewritten
- `vol/volume..group`
  - description rewritten
- `vol/volume..install`
  - description rewritten
- `vol/volume..user`
  - description rewritten

## v3.0.0-rc57


### Added

- `cluster/listener.public_metrics`
- `cluster/listener.vsock_port`
- `cluster/node.allowed_cidrs`
- `cluster/node.allowed_urls`
- `cluster/pool.loop.fs_type`
- `node/listener.public_metrics`
- `node/listener.vsock_port`
- `node/node.allowed_cidrs`
- `node/node.allowed_urls`
- `node/pool.loop.fs_type`
- `svc/container.kvm.bridge`
- `svc/container.kvm.cdrom`
- `svc/container.kvm.cloud_init`
- `svc/container.kvm.disk`
- `svc/container.kvm.image`
- `svc/container.kvm.memory`
- `svc/container.kvm.network`
- `svc/container.kvm.network_filter`
- `svc/container.kvm.osinfo`
- `svc/container.kvm.vcpus`
- `svc/container.kvm.virtinst_args`
- `svc/container.kvm.vsock_port`

### Changed

- `cluster/network.lan.dev`
  - description rewritten
- `cluster/pool.dorado.fs_type`
  - types: dorado, drbd, freenas, hoc, loop, pure, rados, symmetrix, truenas, vg -> dorado, drbd, freenas, hoc, pure, rados, symmetrix, truenas, vg
- `cluster/pool.type`
  - default: directory -> loop
  - description rewritten
- `node/network.lan.dev`
  - description rewritten
- `node/pool.dorado.fs_type`
  - types: dorado, drbd, freenas, hoc, loop, pure, rados, symmetrix, truenas, vg -> dorado, drbd, freenas, hoc, pure, rados, symmetrix, truenas, vg
- `node/pool.type`
  - default: directory -> loop
  - description rewritten
- `svc/app.forking.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/app.forking.environment`
  - description rewritten
- `svc/app.forking.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/app.simple.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/app.simple.environment`
  - description rewritten
- `svc/app.simple.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.docker.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.docker.environment`
  - description rewritten
- `svc/container.docker.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.kvm.name`
  - required: true -> unset
- `svc/container.kvm.virtinst`
  - description rewritten
- `svc/container.lxc.create_configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> create_environment
- `svc/container.lxc.create_environment`
  - description rewritten
- `svc/container.lxc.create_secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> create_environment
- `svc/container.oci.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.oci.environment`
  - description rewritten
- `svc/container.oci.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.podman.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.podman.environment`
  - description rewritten
- `svc/container.podman.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.docker.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.docker.environment`
  - description rewritten
- `svc/task.docker.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.host.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.host.environment`
  - description rewritten
- `svc/task.host.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.oci.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.oci.environment`
  - description rewritten
- `svc/task.oci.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.podman.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.podman.environment`
  - description rewritten
- `svc/task.podman.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `usr/DEFAULT.grant`
  - description rewritten
- `vol/task.docker.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.docker.environment`
  - description rewritten
- `vol/task.docker.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.host.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.host.environment`
  - description rewritten
- `vol/task.host.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.oci.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.oci.environment`
  - description rewritten
- `vol/task.oci.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.podman.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.podman.environment`
  - description rewritten
- `vol/task.podman.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment

## Allowing Apache access to Vagrant-mounted folder under an _enforcing_ SELinux

### Why?

Apache returns a "403 Forbidden" when trying to read a folder with the `vmblock_t` context, which is the default for vboxsf-type mounts (the default mount type used by Vagrant with the VirtualBox provider). The following information was tested on a [Vagrant-managed CentOS 6.5](https://vagrantcloud.com/chef/boxes/centos-6.5) virtual machine.

It appears that it isn't possible to change the SELinux context, either by:
* Passing the `context` mount parameter to Vagrant's `synced_folder` directive, like this:
```Ruby
centos.vm.synced_folder "./", "/var/www/cronkeep", create: true, group: "root", owner: "root",
      mount_options: ["context='system_u:object_r:httpd_sys_content_t'"]
```
The result:
```
Failed to mount folders in Linux guest. This is usually because
the "vboxsf" file system is not available. Please verify that
the guest additions are properly installed in the guest and
can work properly. The command attempted was:

mount -t vboxsf -o uid=`id -u root`,gid=`getent group root | cut -d: -f3`,context='system_u:object_r:httpd_sys_content_t' var_www_cronkeep /var/www/cronkeep
mount -t vboxsf -o uid=`id -u root`,gid=`id -g root`,context='system_u:object_r:httpd_sys_content_t' var_www_cronkeep /var/www/cronkeep

The error output from the last command was:

unknown mount option `context="system_u:object_r:httpd_sys_content_t"'
valid options:
```
* Later on, by trying to mount existing `vagrant` device (which points to the directory we're interested in) to `/var/www/cronkeep` with the `context` option;

* Or by trying to label `/var/www/cronkeep` directly with the right SELinux security context, via:
```Shell
$ chcon -R -t httpd_sys_content_t /var/www/cronkeep
```
This would print a "Operation not supported" error for every attempted file in the target folder.

### The plan

If we're not able to change the SELinux context of our mounted directory from `vmblock_t` to one that Apache is allowed access to (e.g. `httpd_sys_content_t`), we have to adapt and change what Apache is allowed access to, in this case the `vmblock_t` security context.

### Prerequisites

* Make sure we're running in _enforcing_ mode:

```Shell
$ sestatus
SELinux status:                 enabled
SELinuxfs mount:                /selinux
Current mode:                   enforcing
Mode from config file:          permissive
Policy version:                 24
Policy from config file:        targeted
```

* Check the current SELinux context assigned to `/var/www/cronkeep`:

```Shell
$ ls -alZ
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 .
drwxr-xr-x. root root system_u:object_r:var_t:s0       ..
drwxr-xr-x. root root system_u:object_r:httpd_sys_script_exec_t:s0 cgi-bin
drwxr-xr-x. root root system_u:object_r:vmblock_t:s0   cronkeep
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 error
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 html
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 icons
```

* Install SELinux utilities:
```Shell
$ yum -y install policycoreutils-python
```

### Allow Apache access to vmblock_t through a custom policy module

This tutorial is based on Red Hat's manual on [audit2allow](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Security-Enhanced_Linux/sect-Security-Enhanced_Linux-Fixing_Problems-Allowing_Access_audit2allow.html).

* Access http://cronkeep.centos so denied calls would get logged to `/var/log/audit/audit.log`
* Now let's see the contents of the log in a human-readable format:
```Shell
$ audit2allow -w -a
```
* To see the rules that would allow access:
```Shell
$ audit2allow -a
``` 
* We're moving on to create the policy module based on those rules. We're making sure only rules related to `vmblock_t` are included:
```Shell
$ grep vmblock_t /var/log/audit/audit.log | audit2allow -M httpd_vboxsf
```
A Type Enforcement file, `httpd_vboxsf.te`, and a policy package file, `httpd_vboxsf.pp`, have now been generated in the current working directory.

* Finally, we're installing the new policy module:
```Shell
$ semodule -i httpd_vboxsf.pp
```
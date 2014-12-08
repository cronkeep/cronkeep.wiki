# Developer Guide

## Allowing access to Vagrant-mounted dir under an _enforcing_ SELinux

### Prerequisites

* Make sure we're running in _enforcing_ mode:

```Shell
$ setenforce 1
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
$ ls -alZ /var/www
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 .
drwxr-xr-x. root root system_u:object_r:var_t:s0       ..
drwxr-xr-x. root root system_u:object_r:httpd_sys_script_exec_t:s0 cgi-bin
drwxr-xr-x. root root system_u:object_r:vmblock_t:s0   cronkeep
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 error
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 html
-rw-r--r--. root root unconfined_u:object_r:httpd_sys_content_t:s0 httpd_vboxsf.pp
-rw-r--r--. root root unconfined_u:object_r:httpd_sys_content_t:s0 httpd_vboxsf.te
drwxr-xr-x. root root system_u:object_r:httpd_sys_content_t:s0 icons
```

### Allow Apache access to vmblock_t through a custom policy module

This tutorial is based on Red Hat's manual on [audit2allow](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Security-Enhanced_Linux/sect-Security-Enhanced_Linux-Fixing_Problems-Allowing_Access_audit2allow.html)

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
We now get a Type Enforcement file (`httpd_vboxsf.te`) and a policy package file (`httpd_vboxsf.pp`).
* Finally, we're installing the new policy module:
```Shell
semodule -i httpd_vboxsf.pp
```
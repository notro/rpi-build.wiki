rpi-build is a tool to build, install and release Linux kernels for the Raspberry Pi.

This can be done on the Raspberry Pi itself, or on another build machine. [rpi-update](https://github.com/Hexxeh/rpi-update) is used to install the resulting kernel.  
The resulting firmware can be installed directly from the build directory, or from github like the official Raspberry Pi kernel.

### Install
```text
sudo wget https://raw.githubusercontent.com/notro/rpi-build/master/rpi-build -O /usr/bin/rpi-build && sudo chmod +x /usr/bin/rpi-build

# the first run checks dependencies and installs all files
$ rpi-build

Missing dependencies:
- bc
- ncurses library (used by make menuconfig)
- sshpass

sudo apt-get --yes install bc libncurses5-dev sshpass
Install dependencies? [Y/n]
[...]
The following NEW packages will be installed:
  bc libncurses5-dev libtinfo-dev sshpass
[...]
Installing rpi-build to /home/pi/rpi-build:
[...]
```


### Use
```text
$ rpi-build [option tasks] release target
```

[Manual](Manual)

Examples
--------

### Build and install Linux 3.14.3 from linux.org on the Raspberry Pi itself.
This takes > 3.5 hours

I'm not sure if video works though. I used a serial console. There is USB and networking support now.  
Heavy network to disk copy makes it sluggish. Probably the USB driver's fault.

```text
$ rpi-build use[stdlib] LINUX_ORG_VERSION=3.14.3 linux install
Workdir: /home/pi/workdir
(in /home/pi/rpi-build/stdlib)
Release: linux
Package: issue106
Package: rpi_tools
Package: rpi_firmware
Package: uboot
Package: linux_org
wget --progress=dot:mega -O '/home/pi/rpi-build/downloads/raspberrypi-firmware-f15c3b5e4018b974de30d95d3173b1e936f66bd7.tar.gz' 'https://github.com/raspberrypi/firmware/archive/f15c3b5e4018b974de30d95d3173b1e936f66bd7.tar.gz'
[...]
wget --progress=dot:mega -O '/home/pi/rpi-build/downloads/git.denx.de--p-u-boot-u-boot-arm.git-cc49da249cf2f380d2fed5571fad65ce6494fc95.tar.bz2' 'http://git.denx.de/?p=u-boot/u-boot-arm.git;a=snapshot;h=cc49da249cf2f380d2fed5571fad65ce6494fc95;sf=tbz2'
[...]
wget --progress=dot:mega -O '/home/pi/rpi-build/downloads/linux-3.14.3.tar.xz' 'https://www.kernel.org/pub/linux/kernel/v3.x/linux-3.14.3.tar.xz'
[...]
Target 'fetch' done

tar -x --checkpoint=100 --checkpoint-action=dot -C /home/pi/workdir -f /home/pi/rpi-build/downloads/raspberrypi-firmware-f15c3b5e4018b974de30d95d3173b1e936f66bd7.tar.gz
[...]
tar -x --checkpoint=100 --checkpoint-action=dot -C /home/pi/workdir -f /home/pi/rpi-build/downloads/git.denx.de--p-u-boot-u-boot-arm.git-cc49da249cf2f380d2fed5571fad65ce6494fc95.tar.bz2
[...]
tar -x --checkpoint=100 --checkpoint-action=dot -C /home/pi/workdir -f /home/pi/rpi-build/downloads/linux-3.14.3.tar.xz
[...]
Target 'unpack' done

Linux kernel version: 3.14.3
Target 'patch' done

cd /home/pi/workdir/linux && ARCH=arm  make bcm2835_defconfig
[...]
cp /home/pi/workdir/linux/.config /home/pi/workdir/linux/.config.defconfig
cd /home/pi/workdir/linux && scripts/config --enable CONFIG_IKCONFIG
cd /home/pi/workdir/linux && scripts/config --enable CONFIG_IKCONFIG_PROC
cd /home/pi/workdir/linux && yes "" | ARCH=arm  make oldconfig
[...]
cd /home/pi/workdir/linux && scripts/config --enable PROC_DEVICETREE
cd /home/pi/workdir/linux && yes "" | ARCH=arm  make oldconfig
[...]
Target 'config' done

cd /home/pi/workdir/linux && ARCH=arm  make -j2
[...]
cd /home/pi/workdir/u-boot &&  ./MAKEALL --continue rpi_b
[...]
/home/pi/workdir/u-boot/tools/mkimage -T script -d /home/pi/workdir/boot.scr /home/pi/workdir/boot.scr.uimg
[...]
Target 'kbuild' done

[...]
cd /home/pi/workdir/linux && ARCH=arm  make INSTALL_MOD_PATH=/home/pi/workdir/modules firmware_install
[...]
Target 'kmodules' done

Target 'external' done

rm -rf /home/pi/workdir/out
mkdir -p /home/pi/workdir/out
[...]
Target 'build' done

Update rpi-update to ensure FW_REPOLOCAL support:
sudo wget https://raw.github.com/Hexxeh/rpi-update/master/rpi-update -O /usr/bin/rpi-update && sudo chmod +x /usr/bin/rpi-update
[...]
sudo UPDATE_SELF=0 SKIP_BACKUP=1 SKIP_REPODELETE=0 SKIP_DOWNLOAD=1 FW_REPOLOCAL=/home/pi/workdir/out rpi-update '2014-06-03 22:00:41 +0000'
[...]
Target 'install' done

$ sudo reboot
$ uname -a
Linux raspberrypi 3.14.3 #1 Tue Jun 3 21:49:39 UTC 2014 armv6l GNU/Linux

```
The result is in workdir/out



### Default rpi Linux with builtin IPV6 on the Raspberry Pi itself.
Install the default rpi Linux with IPv6 support built into the kernel proper (kernel.img)

It will download the kernel source that matches the latest raspberrypi/firmware release.

Start menuconfig and change:
Networking support --> Networking options --> The IPv6 protocol : Press y which makes the M a star, then Exit
```text
$ rpi-build use[stdlib] rpi_linux_master menuconfig
```
Show the configuration changes
```text
$ rpi-build use[stdlib] rpi_linux_master diffconfig
[...]
 IPV6 m -> y
 LOCALVERSION "" -> "+"
```
When building from the raspberrypi/linux repo, LOCALVERSION is set to + [automatically](http://lxr.free-electrons.com/source/scripts/setlocalversion) by make, but since we use a tarball rpi-build must set it. rpi-update depends on this.

Build and install (this takes >11 hours)
```text
$ rpi-build use[stdlib] rpi_linux_master install
$ sudo reboot
$ uname -a
Linux raspberrypi 3.12.20+ #1 PREEMPT Wed Jun 4 10:18:25 UTC 2014 armv6l GNU/Linux
$ ifconfig
eth0      Link encap:Ethernet  HWaddr b8:27:eb:39:78:8f
          inet addr:192.168.10.167  Bcast:192.168.10.255  Mask:255.255.255.0
          inet6 addr: fe80::ba27:ebff:fe39:788f/64 Scope:Link
[...]
lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
[...]

```



### IPv6 kernel built on Ubuntu 14.04
Task: Release a kernel based on the offical one with IPv6 built into the kernel proper.

Building takes ~90mins on my old machine running on one core.

Install ruby: sudo apt-get install ruby1.9.1  
Install rpi-build and run it to install dependencies.  
Configure git:
```text
git config --global user.name "your name"
git config --global user.email "your email"
```

Create a github repo with a README so it can be cloned (Initialize this repository with a README).

Create a release directory
```text
mkdir ipv6; cd ipv6
```
Clone the firmware repo (the name 'rpi-firmware' let's rpi-build pick it up automatically as FW_REPO)
```text
git clone https://github.com/notro/rpi-build-test rpi-firmware
```
Create file: Rakefile
```text
# Packages :issue106, :rpi_tools, :rpi_firmware
require 'stdlib/base'
# Package :rpi_linux
require 'stdlib/rpi-linux'

package :ipv6 do
  # use late variable expansion, because 'KERNEL_RELEASE' is set during the build target
  Readme.desc { "Linux kernel release #{VAR['KERNEL_RELEASE']} with builtin IPv6 support for the Raspberry Pi." }
  # IPV6 builtin
  config 'IPV6', :enable
end

release :ipv6_linux => [:issue106, :rpi_tools, :rpi_firmware, :rpi_linux, :ipv6] do
  Readme.body = """
Changelog
---------
No changes, first release.
"""
  # used by the commit target
  # single empty line between subject and body (if a body is needed).
  # Formatting suggestion: http://stackoverflow.com/questions/2290016/git-commit-messages-50-72-formatting
  ENV['COMMIT_MESSAGE'] = """Linux kernel with builtin IPv6 support

Based on the offical kernel.
"""
end

```
Build
```text
$ rpi-build log ipv6_linux build
Temporary logfile: /tmp/rpi-build20140603-7377-ebrpf5.log

$ head workdir/build.log
Start: 2014-06-03 20:53:21 +0200

Commandline arguments: log ipv6_linux build

Workdir: /home/pi/ipv6/workdir
[...]

$ tail workdir/build.log
[...]
Target 'build' done


End: 2014-06-03 22:22:29 +0200

```
Then we test the kernel before we release it:
```text
$ rpi-build ipv6_linux install SSHIP=<ip address of Raspberry Pi>
Workdir: /home/pi/ipv6/workdir
Release: ipv6_linux
Package: issue106
Package: rpi_tools
Package: rpi_firmware
Package: rpi_linux
Package: ipv6
cd /home/pi/ipv6/workdir/out; tar -zcf /home/pi/ipv6/workdir/archive.tar.gz *
Target 'archive' done

sshpass -e ssh -o LogLevel=quiet -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no  pi@192.168.10.167 "rm -rf rpi-build-archive; mkdir rpi-build-archive"
cat /home/pi/ipv6/workdir/archive.tar.gz | sshpass -e ssh -o LogLevel=quiet -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no  pi@192.168.10.167 "cd rpi-build-archive; tar zxvf -"
Target 'transfer' done

sshpass -e ssh -o LogLevel=quiet -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no  pi@192.168.10.167 "stat --printf=%Y /usr/bin/rpi-update"
sshpass -e ssh -o LogLevel=quiet -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no  pi@192.168.10.167 "sudo UPDATE_SELF=0 SKIP_BACKUP=1 SKIP_REPODELETE=0 SKIP_DOWNLOAD=1 FW_REPOLOCAL=rpi-build-archive rpi-update '2014-06-04 00:14:43 +0200' 1>&2"
 *** Raspberry Pi firmware updater by Hexxeh, enhanced by AndrewS and Dom
 *** Running pre-install script
     Work around rpi-update issue #106
 *** Updating firmware
 *** Updating kernel modules
 *** depmod 3.12.20+
 *** Updating VideoCore libraries
 *** Using HardFP libraries
 *** Updating SDK
 *** Running ldconfig
 *** Storing current firmware revision
 *** Running post-install script
     /lib/firmware
 *** Deleting downloaded files
 *** Syncing changes to disk
 *** If no errors appeared, your firmware was successfully updated to 2014-06-04 00:14:43 +0200
 *** A reboot is needed to activate the new firmware

Target 'install' done

```
On the Pi:
```text
$ cat /boot/.firmware_revision
2014-06-04 00:14:43 +0200
$ sudo reboot
$ uname -a
Linux raspberrypi 3.12.20+ #1 PREEMPT Tue Jun 3 22:17:21 CEST 2014 armv6l GNU/Linux
```
Release it
```text
$ rpi-build ipv6_linux commit
Workdir: /home/pi/ipv6/workdir
Release: ipv6_linux
Package: issue106
Package: rpi_tools
Package: rpi_firmware
Package: rpi_linux
Package: ipv6
rm -rf /home/pi/ipv6/rpi-firmware/*
cp -a /home/pi/ipv6/workdir/out/* /home/pi/ipv6/rpi-firmware
rm -rf /home/pi/ipv6/rpi-firmware/modules/*/{source,build}
cp /home/pi/ipv6/workdir/build.log /home/pi/ipv6/rpi-firmware
cd /home/pi/ipv6/rpi-firmware && git commit -a -m "Linux kernel with builtin IPv6 support

Based on the offical kernel.
"
Target 'commit' done

$ rpi-build ipv6_linux push
Workdir: /home/pi/ipv6/workdir
Release: ipv6_linux
Package: issue106
Package: rpi_tools
Package: rpi_firmware
Package: rpi_linux
Package: ipv6
cd /home/pi/ipv6/rpi-firmware && git push origin master
Username for 'https://github.com': notro
Password for 'https://notro@github.com':
Counting objects: 2035, done.
Compressing objects: 100% (1884/1884), done.
Writing objects: 100% (2033/2033), 21.65 MiB | 1.74 MiB/s, done.
Total 2033 (delta 349), reused 0 (delta 0)
To https://github.com/notro/rpi-build-test
   268ad2e..127b06a  master -> master

Target 'push' done

$ cd rpi-firmware
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.

nothing to commit, working directory clean

$ git log
commit 127b06ab1fefea32a24f3fc6d320e97741da3673
Author: notro <notro@tronnes.org>
Date:   Wed Jun 4 17:29:27 2014 +0200

    Linux kernel with builtin IPv6 support

    Based on the offical kernel.

commit 268ad2e55e1bc49dab2e5d40f21aff7f8fd497e7
Author: notro <notro@tronnes.org>
Date:   Tue Jun 3 20:50:10 2014 +0200

    Initial commit

```

Then as a last test on the Pi:
```text
$ sudo REPO_URI=https://github.com/notro/rpi-build-test rpi-update
$ cat /boot/.firmware_revision
127b06ab1fefea32a24f3fc6d320e97741da3673
$ sudo reboot
$ uname -a
Linux raspberrypi 3.12.20+ #1 PREEMPT Tue Jun 3 22:17:21 CEST 2014 armv6l GNU/Linux
$ ifconfig
eth0      Link encap:Ethernet  HWaddr b8:27:eb:39:78:8f
          inet6 addr: fe80::ba27:ebff:fe39:788f/64 Scope:Link

lo        Link encap:Local Loopback
          inet6 addr: ::1/128 Scope:Host

```



### IPv6 kernel version 3.14 on the next branch
Here we build on the previous example and add a next branch to our firmware repo.

Add to Rakefile
```text
release :ipv6_linux_next => [:issue106, :rpi_tools, :rpi_firmware, :rpi_linux, :ipv6] do
  # raspberrypi/linux branch
  VAR['RPI_LINUX_BRANCH'] = 'rpi-3.14.y'
  # notro/rpi-build-test branch
  VAR['FW_BRANCH'] = 'next'

  Readme.body = """
Changelog
---------
No changes, first release.
"""
  # use late variable expansion, KERNEL_RELEASE is not set yet
  VAR.default('COMMIT_MESSAGE') { """Linux kernel with builtin IPv6 support

Based on the offical kernel #{VAR['KERNEL_RELEASE']}
""" }
end

```
Clean (delete workdir), build and commit
```text
rpi-build log ipv6_linux_next commit clean

```
Push
```text
$ rpi-build ipv6_linux_next push
[...]
cd /home/pi/ipv6/rpi-firmware && git push origin next
[...]
To https://github.com/notro/rpi-build-test
 * [new branch]      next -> next

Target 'push' done

$ cd rpi-firmware
$ git branch
  master
* next
$ git log -1
commit cf9d329e7dc9612f37fb1fcc5920ef338a4dcde5
Author: notro <notro@tronnes.org>
Date:   Wed Jun 4 21:18:06 2014 +0200

    Linux kernel with builtin IPv6 support

    Based on the offical kernel 3.14.4+
```
Install on the Pi
```text
$ sudo REPO_URI=https://github.com/notro/rpi-build-test BRANCH=next rpi-update
$ cat /boot/.firmware_revision
cf9d329e7dc9612f37fb1fcc5920ef338a4dcde5
$ sudo reboot
$ uname -a
Linux raspberrypi 3.14.4+ #1 PREEMPT Wed Jun 4 21:12:26 CEST 2014 armv6l GNU/Linux
```
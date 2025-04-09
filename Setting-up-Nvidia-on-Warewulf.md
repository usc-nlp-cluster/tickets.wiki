Logging my experience setting Nvidia drivers on Warewulf.

# Attempt 2

From my previous attempt, I learned that installing Nvidia drivers on top of the base image causes the image size to balloon to 7GB.
This is a problem because the nodes can't boot from images over 4GB.
Today I will be following [this tutorial](https://ciq.com/blog/splitting-warewulf-images-between-pxe-and-nfs/)
on a system where the boot image stays small, then brings in installed packages over NFS.

I will also document where I depart from the tutorial.

## Root image
I use `rocky-9.4` and copy it to `rocky-9.4-nvidia`.

## Installing some software
Instead of the software in the tutorial, I will install latest Nvidia drivers, as in the [tutorial](https://kb.ciq.com/article/installing-nvidia-drivers) from my last attempt.

## Excluding software from the final image
In the example, they exclude only /opt/*, but this doesn't do much the 3GB that I have to get rid of. 
I'm able to get it below 4GB by excluding the following.
```
[rocky-9.4-nvidia] Warewulf> cat /etc/warewulf/excludes
/boot/
/usr/share/GeoIP
/usr/lib64/*
/usr/lib/*
/usr/share/nvidia
/usr/src/*
/usr/bin/*
```
I notice that the image does not build if `/usr/share/` is eliminated, so I keep that in.
The paths that I exclude will have to be loaded via NSF.

To do load them via NSF, I add
```
nsf:
  export paths:
    - path: /srv/warewulf/chroots/rocky-9.4-nvidia/rootfs/usr/lib64
      export options: rw,sync,no_root_squash
      mount: false
    - path: /srv/warewulf/chroots/rocky-9.4-nvidia/rootfs/usr/lib
      export options: rw,sync,no_root_squash
      mount: false
    - path: /srv/warewulf/chroots/rocky-9.4-nvidia/rootfs/usr/share/nvidia
      export options: rw,sync,no_root_squash
      mount: false
    - path: /srv/warewulf/chroots/rocky-9.4-nvidia/rootfs/usr/src
      export options: rw,sync,no_root_squash
      mount: false
    - path: /srv/warewulf/chroots/rocky-9.4-nvidia/rootfs/usr/bin
      export options: rw,sync,no_root_squash
      mount: false
```
to `/etc/warewulf/warewulf.conf` on `ink-ron`.

I have now arrived at the section *mounting the software on the compute node*, 
but the command I'm told to run `wwctl overlay list -a rocky-9.4-nvidia` doesn't work.
I try creating an overlay with that name, but now the `FILES/DIRS` just says 0 when I run the command. 
Not sure yet how to proceed, will continue tomorrow.


# Attempt 1

My current task is [creating an image with Nvidia drivers](https://kb.ciq.com/article/installing-nvidia-drivers).
I got to the step where I need to run 
```bash
wwctl image import file://rockylinux-9-nvidia-v1.tar rockylinux-9-nvidia-v1
```
and I ran into the issue 
```
ERROR: unknown command "image" for "wwctl".
```
I got it to work with
```
wwctl container import file://root/rockylinux-9-nvidia/rockylinux-9-nvidia-v1.tar
```
I accidentally removed the name at the end of the command, so it got automatically named to `rockylinux-9-nvidia-v1.tar`.

<img width="784" alt="Screenshot 2025-04-07 at 3 42 40 PM" src="https://github.com/user-attachments/assets/23e9ea58-7961-4763-b3d4-90835028af20" />

`ink-ellie` seems to be unable to boot the image after I assigned it. I'm going to retry installing drivers using the shell method instead in the second half of the article, except instead of using the docker image from the article, I copied the container `rocky-9.4-new` to `rocky-9.4-new-nvidia`.

<img width="784" alt="Screenshot 2025-04-07 at 3 57 58 PM" src="https://github.com/user-attachments/assets/cc0cdad3-56cb-48b4-94e0-7a9c35b63860" />

This new setup doesn't seem to work either.
Resetting to the previous image (`rocky-9.4-new`) to see if it will boot now.

Now it can't seem to boot from `rocky-9.4-new` either:

<img width="992" alt="Screenshot 2025-04-07 at 4 02 32 PM" src="https://github.com/user-attachments/assets/18813709-d216-4feb-a750-7fdf2a0d822b" />



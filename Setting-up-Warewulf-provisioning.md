Logging our experiences setting up Warewulf.

# NVIDIA setup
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

`ink-ellie` seems to be unable to boot the image after I assigned it. I'm going to retry installing drivers using the shell method instead in the second half of the article, except instead of using the docker image from the article, I copied the container `rocky-9.4-new` to `rocky-9.4-new-nvidia`. 
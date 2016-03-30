Instead of picking kernel source package using `linux-lts-wily` or `linux-image-4.2.0-XX-generic`, we use official Ubuntu source repo as upstream.

The repo address is described in official document:

https://wiki.ubuntu.com/Kernel/Dev/KernelGitGuide

We choose ubuntu-trusty repo:

```
git clone git://kernel.ubuntu.com/ubuntu/ubuntu-trusty.git
```


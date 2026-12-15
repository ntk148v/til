# Linux kernel live patching

Source:

- <https://www.redhat.com/en/topics/linux/what-is-linux-kernel-live-patching>
- <https://events.linuxfoundation.org/wp-content/uploads/2024/05/Linux-Livepatch_-Introduction-Mentorship-Webinar-5-22-24.pdf>

- Linux kernel live patching is a way to apply critical and important security patches to a running Linux kernel, without the need to reboot or interrupt runtime.
- There is a difference between a patch and update.
  - An update is a new, more minor version of a package and it can contain bug fixes, performance improvements, new features, edits at the command line, and other enhancements.
  - A patch is a partial snippet of code that fixes a vulnerability in the existing version.
- In practice, the priority for live patching has been major security vulnerabilities.
- Without live patching, apply a patch requires the reboot of patched service or app in order to load the new changes of the patched version.
- The initial project - ksplice was created by Jeff Arnold what he called ['rootless kernel security updates'](https://lwn.net/Articles/279378/). What Arnold and subsequent projects for Linux kernel live patching did was use tools within the kernel space to load kernel modules.
- Linux system operations are divided into two sections: the user space (where all the services and applications operate), and the kernel space (where the core system operations are). What kernel live patching tools do is create a kernel module out of the patched code, the using the ftrace (function trace) tool to route from the obsolete function to the new replacement function, patch module, or patched function.

![](https://www.redhat.com/rhdc/managed-files/styles/default_1600/private/RHEL_424549_0119.png.webp?itok=6cD2Tlag)

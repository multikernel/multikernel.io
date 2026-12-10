---
layout: post
title: "A Kernel Is a File Descriptor"
date: 2026-12-09 10:00:00 -0800
categories: [multikernel, linux-kernel, api-design, kexec]
author: Cong Wang, Founder and CEO
excerpt: "Unix made files out of devices, pipes and sockets, and Linux made one out of a process with pidfd. In multikernel Linux we have taken the idea one level further: a whole running kernel is now a file descriptor. kexec_file_load() returns a handle to the spawn kernel it loads, and that handle is how you start it, give it a command line for one run, halt it gracefully or by force, and ask what it is doing. Close the descriptor and the kernel keeps running. Pass it to another process and that process can manage the kernel. Even the reverse direction is a descriptor: a standby kernel takes over a failed host through an fd it could only use because the host granted it. Here is the design, why we threw away the reboot() commands it replaces, and where it goes next."
---

Unix has one idea that has outlived almost everything else in it: if something can be named, opened, waited on and closed, make it a file. Devices became files, then pipes, then sockets. In 2019 Linux turned the process itself into one with [pidfd](https://man7.org/linux/man-pages/man2/pidfd_open.2.html){:target="_blank" rel="noopener noreferrer"}, and a whole class of PID reuse races went away.

Multikernel Linux runs several independent kernels side by side on one machine, each on its own CPUs and its own memory. A kernel the host starts this way is a *spawn*. Until recently a spawn was managed the way a process was managed before pidfd: by a number, through a system call that was never meant for it.

In 7.0.0-mk6, a spawn kernel becomes a file descriptor of the host kernel.

```c
int fd = kexec_file_load(image_fd, initrd_fd, cmdline_len, cmdline,
                         KEXEC_FILE_MULTIKERNEL | KEXEC_FILE_MK_ID(1));
```

That `fd` is the kernel. You start it with an ioctl, halt it with another, ask it for its state with a third. You can hand it to a less privileged process over a Unix socket. You can close it and the kernel keeps running. This post walks through the design, what it replaced, and what comes next.

## How We Got Here: Three reboot() Commands

The first version of multikernel started and stopped a spawn with three new commands for the `reboot()` system call: `LINUX_REBOOT_CMD_MULTIKERNEL`, `_HALT` and `_HALT_FORCE`. Each took an opaque pointer to a struct carrying an instance id. It was the shortest path from "kexec can load an image" to "a second kernel boots", and it worked well enough to get us through [benchmarks](/2026/08/17/multikernel-will-it-scale/), an arm64 and a RISC-V port, and [crash takeover](/2026/11/11/why-kdump-should-be-obsolete/).

It also had every problem a numeric handle has, plus a few of its own:

- **No handle.** `reboot()` returns 0 or an error. Every later operation named the instance by id again, and nothing tied that id to the instance the caller had in mind. Delete an instance, create a new one with the same id, and an old script halts the wrong kernel.
- **The wrong lock.** `reboot()` runs under `system_transition_mutex`, the lock that serializes real reboot, suspend and hibernation. Starting a spawn kernel was serialized against putting the host to sleep, for no reason other than which system call we had borrowed.
- **One opaque pointer.** Every new parameter meant growing a struct passed through an interface whose other users take no argument at all. There was no clean place for a command line, a timeout or a flag.
- **A fixed command line.** The kernel command line was baked in at load. Running the same image with a different entrypoint, a different address or a different lockdown level meant loading it again.
- **Nothing to read back.** Once loaded, the only way to see what an image was loaded with was `/proc/kimage`, a global text file that every tool had to parse.

pidfd taught us what the fix looks like. We did not want a better number. We wanted a handle.

## The Design in One Paragraph

`kexec_file_load()` with `KEXEC_FILE_MULTIKERNEL` returns a file descriptor for the instance it loaded. The descriptor is a handle in the pidfd sense: the instance has its own lifetime, independent of any process, and the descriptor is how a process starts it, halts it and reads its state. A second flag, `KEXEC_FILE_MK_OPEN`, returns a descriptor for an instance that already exists without loading anything. The three `reboot()` commands are gone.

There is no new system call. The whole user API is one new flag, one ioctl magic number (`0xB9`), and four structs in `include/uapi/linux/kexec.h`:

```c
#define KEXEC_MK_IOC_START   _IOW (0xB9, 1, struct kexec_mk_start)
#define KEXEC_MK_IOC_HALT    _IOW (0xB9, 2, struct kexec_mk_halt)
#define KEXEC_MK_IOC_INFO    _IOWR(0xB9, 3, struct kexec_mk_info)
#define KEXEC_MK_IOC_CMDLINE _IOWR(0xB9, 5, struct kexec_mk_cmdline)
#define KEXEC_MK_IOC_FENCE   _IO  (0xB9, 6)
```

## Why kexec_file_load()

It would have been easy to add a new system call, `mk_open()` or similar. We chose not to, because `kexec_file_load()` is already the place where every security decision about loading a kernel is made:

- `CAP_SYS_BOOT` is checked there.
- `kexec_load_disabled` and the kexec lockdown reason are enforced there.
- The LSM and IMA hooks that verify and measure kernel images run there.
- Signature verification of the image happens there.

A spawn kernel is a kexec image that boots on other CPUs instead of replacing the running kernel. Returning its handle from the call that loads it means the handle is born exactly where the image passed every check, with no second path to audit. Opening an existing instance with `KEXEC_FILE_MK_OPEN` loads nothing, so it needs `CAP_SYS_BOOT` and nothing more, and it does not take the kexec lock.

## A Kernel in Your fd Table

Here is the complete life of a spawn, in C:

```c
/* Load: returns a handle to instance 1 */
const char base[] = "console=mktty0 root=/dev/vda init=/sbin/kerf-init";
int fd = kexec_file_load(image_fd, initrd_fd, sizeof(base), base,
                         KEXEC_FILE_MULTIKERNEL | KEXEC_FILE_MK_ID(1));

/* Start it, with a command line for this run only */
const char run[] = "console=mktty0 root=/dev/vda init=/sbin/kerf-init "
                   "lockdown=integrity";
struct kexec_mk_start start = {
	.cmdline     = (__u64)(uintptr_t)run,
	.cmdline_len = sizeof(run),
};
ioctl(fd, KEXEC_MK_IOC_START, &start);

/* Ask what it is doing */
struct kexec_mk_info info = { .size = sizeof(info) };
ioctl(fd, KEXEC_MK_IOC_INFO, &info);      /* info.state == KEXEC_MK_STATE_ACTIVE */

/* Ask it to stop, and wait up to 30 seconds */
struct kexec_mk_halt halt = { .timeout_ms = 30000 };
ioctl(fd, KEXEC_MK_IOC_HALT, &halt);

/* Drop the handle; the instance itself is untouched */
close(fd);
```

Four things in that snippet are deliberate, and each one comes from lessons pidfd already learned.

**Closing does nothing.** A descriptor is a handle, not an owner. [kerf](https://github.com/multikernel/kerf){:target="_blank" rel="noopener noreferrer"}, our command line tool, has no daemon: `kerf start` returns and exits, and the kernel it started must outlive it. So `close()` drops the reference and nothing else.

**The descriptor pins the instance, not the id.** The fd holds a reference on `struct mk_instance` itself, through its existing kref, not on its image and not on its run. It can therefore never come to mean a later instance that happens to reuse the id. This is precisely the guarantee pidfd gives for a `struct pid`, and it is the reason a handle is worth having at all.

**Unload and delete are never blocked by open descriptors.** After an unload the instance is back to `READY` and a start returns `ENOEXEC`; a later load makes the same fd useful again. After a delete every ioctl returns `ENODEV`. Holding a descriptor cannot pin a machine's CPUs or memory hostage.

**Permission is checked once, at open.** Every descriptor for an instance is equal, and none of the ioctls checks a capability again. A privileged supervisor can open an instance and pass the fd over `SCM_RIGHTS` to an unprivileged agent that is allowed to start and stop that one kernel and nothing else on the machine. Authority over a kernel becomes something you can delegate with the same tool you use to delegate access to a file.

```
   privileged supervisor                  unprivileged agent
  ┌───────────────────────┐   SCM_RIGHTS  ┌───────────────────────┐
  │ fd 5 ─┐               │ ────────────> │ fd 3 ─┐               │
  └───────┼───────────────┘               └───────┼───────────────┘
          │                                       │
          v                                       v
        ┌────────────────────────────────────────────┐
        │ [mk-instance]  instance 1                  │
        │   state: ACTIVE   CPUs 8-15   16 GiB       │
        └────────────────────────────────────────────┘
          the agent can start, halt and inspect this
          kernel, and no other on the machine
```

## One Image, Many Runs

Because a start is now a call with arguments, the command line can move to where it belongs: the start. `struct kexec_mk_start` carries an optional command line that replaces the load-time one for that run only. The load-time one is kept and is what any later start without its own command line boots with.

The kernel does not merge the two. Composing a command line from a base and per-run additions is policy, and policy is user space's job. kerf does it: `kerf load` records a base, and `kerf start` builds each run from it.

```console
$ sudo kerf load web --kernel=/boot/vmlinuz --initrd=/boot/initrd.img
$ sudo kerf start web --entrypoint="/usr/bin/redis-server" --ip=10.0.0.50
$ sudo kerf kill web
$ sudo kerf start web --entrypoint="/bin/sh" --append=loglevel=7
$ sudo kerf kill web
$ sudo kerf start web --lockdown=integrity --deny=kcore
```

Three runs, three different kernels in every way that matters to the workload, and the image was verified and loaded once. Each run is independent: a start without `--lockdown` after a locked-down run is not locked down.

Making the command line a start-time argument could have opened a hole, since it carries security settings such as `lockdown=`. Two things close it. The per-run command line is measured by IMA exactly as the load-time one is, so an attested system still sees what each run booted with. And the authority to choose it comes from the descriptor, which already required `CAP_SYS_BOOT`. Whoever holds the handle decides how the kernel runs; handing someone the fd hands them that decision too, and nothing more.

`KEXEC_MK_IOC_CMDLINE` reads the load-time command line back. With it, listing images no longer needs a global file: `kerf show` walks `/sys/fs/multikernel/instances`, opens each instance with `KEXEC_FILE_MK_OPEN`, and asks the descriptor. `/proc/kimage` is gone. The directory is only a list of names; everything about an instance comes from its handle.

## The Reverse Direction: Fencing Your Host

So far the descriptor points down, from a host to a kernel it spawned. There is one case where it must point up.

[kmorph](https://github.com/multikernel/kmorph){:target="_blank" rel="noopener noreferrer"} keeps a successor kernel running beside the machine's main kernel. When the main kernel crashes or hangs, the successor stops every CPU the dead kernel owned and takes the machine over in about a second. Stopping another kernel's CPUs is the most dangerous operation in the whole system, and under the old API it was a `reboot()` command any spawn could issue against instance 0.

With descriptors, it is a capability that has to be granted. The host starts the successor with `KEXEC_MK_START_MAY_FENCE`:

```c
struct kexec_mk_start start = { .flags = KEXEC_MK_START_MAY_FENCE };
ioctl(fd, KEXEC_MK_IOC_START, &start);
```

Inside that spawn, opening the host's id with `KEXEC_FILE_MK_OPEN` returns a descriptor that accepts exactly one ioctl, `KEXEC_MK_IOC_FENCE`, and refuses everything else with `EOPNOTSUPP`. A spawn cannot start, halt or inspect its host. And the fence itself returns `EPERM` unless the host granted that run the right to fence it. A kernel that was started without the flag cannot take over the machine, no matter what runs inside it.

```
                    host kernel
                         │
     START(MAY_FENCE) ───┤ fd for instance 1
                         v
                  successor spawn
                         │
         MK_OPEN(host) ──┤ fd for the host: FENCE only
                         v
                  FENCE ──> host CPUs stopped by NMI,
                            machine taken over
```

The grant is made by the one party that should make it, and it is carried on an action that already exists, the start, rather than on a sysfs knob or a device tree property someone could flip later.

## The Handle and pidfd, Side by Side

| | a process | a spawn kernel |
|---|---|---|
| Create, get a handle | `clone3(CLONE_PIDFD)` | `kexec_file_load(KEXEC_FILE_MULTIKERNEL)` |
| Handle for one that exists | `pidfd_open()` | `kexec_file_load(KEXEC_FILE_MK_OPEN)` |
| Stop it | `pidfd_send_signal()` | `KEXEC_MK_IOC_HALT` |
| Ask about it | `PIDFD_GET_INFO` | `KEXEC_MK_IOC_INFO` |
| Safe against id reuse | pins `struct pid` | pins `struct mk_instance` |
| Delegate it | `SCM_RIGHTS` | `SCM_RIGHTS` |
| Wait for it to end | `poll()`, `waitid(P_PIDFD)` | `poll()` (next) |
| Read its exit status | `waitid()` | `KEXEC_MK_IOC_INFO` (next) |

`struct kexec_mk_info` is extensible the way `struct pidfd_info` is: the caller passes its size, the kernel copies the smaller of the two, and new fields go at the end. The last two rows are where we are going.

## What Comes Next

Everything above has been merged in [multikernel repo](https://github.com/multikernel/linux){:target="_blank" rel="noopener noreferrer"} and used by kerf today. It was the first phase: move every existing operation onto the descriptor with unchanged meaning, add the command line at start, and delete the `reboot()` commands. The constants for the second phase are already in the header, so the ABI will not have to move again.

The second phase makes the descriptor say much more about the kernel behind it:

- **A start that knows whether the kernel booted.** Today an instance is `ACTIVE` as soon as its boot CPU is dispatched. A new `STARTING` state lasts until the spawn reports in from `kernel_init()`, after initcalls have run and the root filesystem is mounted. `KEXEC_MK_IOC_START` with a timeout then returns 0 for a kernel that booted, `ECANCELED` for one that panicked on the way, and `ETIMEDOUT` for one that never said anything.
- **poll().** `EPOLLIN` while the instance is stopped, `EPOLLOUT` while it is running, `EPOLLHUP` once it is deleted. Waiting for a boot to finish, either way, is one `poll()`. A run counter lets a waiter tell its own run's result apart from one that was restarted behind its back.
- **An exit status, the way a container has one.** When PID 1 of a spawn exits, the spawn will power off instead of panicking with "Attempted to kill init!", and report init's wait status. User space decodes it with `WIFEXITED()` and `WEXITSTATUS()`. `kerf wait` will exit with your workload's exit code, from a different kernel.
- **A graceful halt that asks.** A graceful halt will deliver the kernel's existing "please shut down" request to the spawn's init, the Ctrl-Alt-Del path, so systemd, busybox init or a bare application all get to shut down cleanly in their own way. Escalating to a force halt after a timeout stays the caller's choice; the kernel never acts on its own when a timeout expires.
- **The console, kept.** The host will keep the last 256 KiB of each instance's console output whether or not anyone is reading, and `KEXEC_MK_IOC_CONSOLE` will return a read-only stream of it. The log of a kernel that panicked during boot will no longer be lost.

Put together, supervising a kernel will look exactly like supervising a process:

```c
struct kexec_mk_start start = { .timeout_ms = 60000 };
if (ioctl(fd, KEXEC_MK_IOC_START, &start) < 0)
	dump_console(ioctl(fd, KEXEC_MK_IOC_CONSOLE));  /* why it did not boot */

struct pollfd p = { .fd = fd, .events = POLLIN };
poll(&p, 1, -1);                                    /* the kernel has stopped */

struct kexec_mk_info info = { .size = sizeof(info) };
ioctl(fd, KEXEC_MK_IOC_INFO, &info);
if (info.stop_reason == KEXEC_MK_STOP_EXITED && WIFEXITED(info.exit_status))
	printf("workload exited with %d\n", WEXITSTATUS(info.exit_status));
```

An event loop that already manages processes through pidfds can manage whole kernels with the same `epoll` set.

## Conclusion

The step from "a process is a number" to "a process is a file descriptor" took Linux 28 years, from its first release in 1991 to pidfd in 2019, and it closed PID reuse races that had been worked around for just as long. We did not want multikernel to repeat the first half of that history. A spawn kernel is not a special object reached through a borrowed system call. It is a file descriptor: born where the image passes every security check, safe against reuse of its id, cheap to drop, easy to delegate, and, when a host grants it, able to point back up and take over the machine.

It turns out that a whole kernel fits behind `open`, `ioctl`, `poll` and `close`, which is perhaps the best compliment one can pay to the original Unix idea.

Multikernel is [open source](https://github.com/multikernel/linux){:target="_blank" rel="noopener noreferrer"}, and so are [kerf](https://github.com/multikernel/kerf){:target="_blank" rel="noopener noreferrer"} and [kmorph](https://github.com/multikernel/kmorph){:target="_blank" rel="noopener noreferrer"}. If you build orchestration, supervisors or sandboxes and want to manage kernels the way you manage processes, we would like to hear from you at [contact@multikernel.io](mailto:contact@multikernel.io).

Hard problems, fast systems. Operating systems, runtimes, isolation. I build **kern**.

## kern

**Containers in milliseconds, and nothing running in between.** One static binary, rootless, no
daemon: each box is fenced by the Linux kernel itself (namespaces, cgroups v2, seccomp), starts in
milliseconds and uses 0 RAM when nothing runs. The same binary on a laptop, a server and an ARM board.

```sh
curl -fsSL https://raw.githubusercontent.com/getkern/kern/main/install.sh | sh
```

[getkern.dev](https://getkern.dev) · [kern on GitHub](https://github.com/getkern/kern) · [Kern Sandbox for Python and npm](https://getkern.dev/guide/sandbox.html)

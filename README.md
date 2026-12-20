Hard problems, fast systems. Operating systems, runtimes, isolation. I build **kern**.

## kern

**Containers in milliseconds, and nothing running in between.** One static binary, rootless, no
daemon: each box is fenced by the Linux kernel itself (namespaces, cgroups v2, seccomp), starts in
milliseconds and uses 0 RAM when nothing runs. The same binary on a laptop, a server and an ARM board.

**New: Kern Browser, a sandbox for the web.** Talk or type, and the AI you choose works in an
isolated browser instead of on your computer. Linux, Windows and macOS, with local models on your own
GPU.

<a href="https://getkern.dev"><img src="https://raw.githubusercontent.com/getkern/kern/main/assets/kern-browser-tour-v7.gif" width="720" alt="Kern Browser: the AI works in an isolated browser, with the chat beside it."></a>

```sh
curl -fsSL https://raw.githubusercontent.com/getkern/kern/main/install.sh | sh
```

[getkern.dev](https://getkern.dev) · [kern on GitHub](https://github.com/getkern/kern) · [Kern Browser](https://getkern.dev/guide/browser.html) · [Kern Sandbox for Python and npm](https://getkern.dev/guide/sandbox.html)

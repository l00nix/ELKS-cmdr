# External builds and EPT

ELKS [merged the external build](https://github.com/ghaerr/elks/pull/2858).
From a configured ELKS tree, run `./buildext.sh cmdr`, then rebuild the image.
The script updates the checkout in `extapps/cmdr`. Check `cmdr --version` in
the running image. The [original patch](elks-apps.patch) is historical.

The [upstream EPT recipe](https://github.com/sammothxc/ept/pull/12) was merged.
The builder follows plain release tags for stable packages. The original server
and [8088retro](http://ept.8088retro.com/) publish on separate schedules.
See the [installation commands](../README.md#install-with-ept).

Both recipes install `/bin/cmdr` and `/lib/man1/cmdr.1`. The manual includes
the TUI notices. The 8088retro package and release ZIP also include
`/lib/cmdr/copying`. Paths fit FAT 8.3.

The build uses the configured IA16 toolchain and matching ELKS libc. It
compiles the [vendored TUI](../vendor/elks-tui/README.md) directly and audits
8086 instructions and near memory. Only the executable is needed to run cmdr.

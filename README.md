# Test files. Do not use

Firmware that is broken **on purpose**, to see that a display goes back to a working version by itself. No display in use looks
here: they look at `https://skaerm.rvso.dev/`. The files are signed with a throwaway key those displays do not trust.

The files are on the branch `site`. They are ESPHome firmware under the GNU GPL version 3. Their source is
[version 1.0.2](https://skaerm.rvso.dev/elpris-skaerm-1.0.2-source.zip) with these changes: this address and the throwaway key
in `packages/update.yaml`, the version number, and

- 1.0.3: signed with a key nobody trusts
- 1.0.4: stops with `abort()` at start
- 1.0.5: looks for updates in a folder that does not exist
- 1.0.6: nothing else, so it works
- 1.0.91: not broken. The coming version 1.0.11, put here for an hour to try updating before the setup page; its source comes with that release

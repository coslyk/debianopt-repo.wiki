### Example for building packages from Github

```YAML
name: moonplayer            # Package name
license: GPL-3.0            # Open source license

source:
  host: github              # Fetch codes from github
  repo: coslyk/moonplayer   # Repo where the source code is stored
  method: build             # Build packages from source
```

You also need to create a `debian-template` directory. It will be copied to the source directory and renamed to `debian`. Within this directories, all `##VERSION` will be replaced with the latest version and all `##RELEASE` will be replaced with the Debian release (like `buster`).

Some examples for `debian-template`:
 * [CMake project](https://github.com/coslyk/debianopt-repo/tree/master/recipes/moonplayer)
 * [Electron project (with npm)](https://github.com/coslyk/debianopt-repo/tree/master/recipes/lx-music-desktop)
 * [Electron project (with yarn and native node modules)](https://github.com/coslyk/debianopt-repo/tree/master/recipes/marktext)
 * [Meson project](https://github.com/coslyk/debianopt-repo/tree/master/recipes/notes-up)
 * [Rust project](https://github.com/coslyk/debianopt-repo/tree/master/recipes/netease-cloud-music-gtk)

### Example for copying packages from Github
This is useful if the developer already provides a `.deb` file from the Github Release page (e.g. most of the Electron projects).

This method is not recommended. Only use it if the project is very difficult to build.

```YAML
name: codium                 # Should be the same with the original package name
license: MIT                 # Open source license

source:
  host: github               # Download packages from Github
  repo: VSCodium/vscodium    # Repo where the source code is stored
  method: copy               # Copy from Github release pages.
                             # The script will search the best matching .deb file.
```

### Example for building packages from 3rd websites
In this case, you also need to define `get_version` and `source_url` to tell the script how to get the latest version and how to download the source code.

In `source_url`, you can use `##VERSION` to refer to the latest version.

```YAML
name: wiznote
license: GPL-3.0

source:
  host: other
  get_version: curl -s 'https://www.wiz.cn/as/blogs/macchangelog.html' | sed 's/.*为知笔记 Mac 版 *\([0-9\.]*\).*/\1/g'
  method: build
  source_url: https://github.com/WizTeam/WizQTClient/archive/##VERSION.tar.gz
```
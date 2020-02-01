### Example for building packages from Github

```YAML
name: moonplayer            # Package name
license: GPL-3.0            # Open source license

source:
  host: github              # Fetch codes from github
  repo: coslyk/moonplayer   # Repo where the source code is stored
  method: build             # Build packages from source
```

In this case, you also need to create a `debian-template` directory. It will be copied to the source directory and renamed to `debian`. Within this directories, all `##VERSION` will be replaced with the latest version and all `##RELEASE` will be replaced with the Debian release (like `buster`).

An example [here](https://github.com/coslyk/debianopt-repo/tree/master/recipes/moonplayer).


### Example for copying packages from Github
This is useful if the developer already provides a `.deb` file from the Github Release page (e.g. most of the Electron project).

```YAML
name: codium                 # Package name, should be the same with the original package name
license: MIT                 # Open source license

source:
  host: github               # Download packages from Github
  repo: VSCodium/vscodium    # Repo where the source code is stored
  method: copy               # Copy from Github release pages.
                             # The building script will search the best matching .deb automatically.
```
### 1. Package only open-source projects
This is a repo for publishing your awesome open-source projects. We don't accept commercial projects.

### 2. Build with the dependencies from the official Debian repositories.
Do not use 3rd dependencies in order to keep the dependencies within this repo clean. (The dependency problem are really troublesome!)

### 3. Pack as a single package
One software = one package. Do not split a package into `abcd` `libabcd1` `libabcd-dev` and so on. Reason is the same above :)

### 4. Do not use the same package name in the official Debian repos.
Or it will break the dependency tree of the official repos.

If you indeed need to do so, consider renaming it (e.g. with suffix `-xxx`) and installing it to another path (e.g. `/opt`).

### 5. Package size are limited to 250MB
It's the limit of Bintray server... T_T

### 6. To be added...
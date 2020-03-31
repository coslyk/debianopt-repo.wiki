### 1. Package only open-source projects
This is a repo for publishing your awesome open-source projects. We don't accept closed-source projects.

### 2. Build with the dependencies from the official Debian repositories.
Do not use 3rd dependencies in order to keep the dependencies within this repo clean. (The dependency problem are really troublesome!)

An exception is that it is allowed for the election projects to have the dependency on `electron` package if they need an electron runtime.

### 3. Pack as a single package
One software = one package. Do not split a package into something like `abcd` `libabcd1` `libabcd-dev` and so on. Reason is the same above :)

### 4. Do not pack the packages which are already exists in Debian's official repository
Avoid breaking the dependency structure in the official repository. Backporting packages is the official backport repository's job :)

### 4. Package size is limited to 250MB
It's the limit of Bintray server... T_T

In general, it's better to make the package as small as possible. (I want to make my Raspberry Pi happy)

### 5. To be added...
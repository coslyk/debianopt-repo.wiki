This is a guide on how to publish packages to this repository.

### 1. Read the packaging rules first.
You need to read the [packaging rules](https://github.com/coslyk/debianopt-repo/wiki/Packaging-rules) first. Only packages which obey the rules will be accepted.

### 2. Fork this repo, clone it and create a new branch
![](https://camo.githubusercontent.com/af66ed3ad2d9fd159b9f5fdc92ba0a1804cff642/68747470733a2f2f692e696d6775722e636f6d2f4766746846417a2e706e67)

You need to create a new branch which is named with the package name.

### 3. For the first time, set up Docker environment
We use Docker to build packages, so you need to set up Docker for the first time:

1. [Install Docker](https://docs.docker.com/install/linux/docker-ce/debian/)
2. [Add your user to the docker group](https://docs.docker.com/install/linux/linux-postinstall/), so that we can use Docker without `sudo`.
3. Build Docker image:
```shell
cd debianopt-repo
docker build -t docker-deb-builder:buster -f docker-deb-builder/Dockerfile-debian-buster .
```

### 4. Write recipe
Write your recipe in the `recipes` folder. Write YAML file and if needed, the `debian-template`. See [YAML file](https://github.com/coslyk/debianopt-repo/wiki/YAML-file) for details.
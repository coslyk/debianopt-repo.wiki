### name
指定包名称。

例：
```
name: wps-office
```

### only-arches（可选）
指定在哪些平台上构建。可选参数为`amd64` `arm64`。

例：
```
only_arches:
  - amd64
```

### source.host
程序代码的托管平台。可选参数为`github` `other`。

### source.repo
当`source.host`为`github`时需要，指定代码所在的仓库。构建脚本将在该仓库上自动检测新版本并构建。

例：
```
source:
  host: github
  repo: coslyk/moonplayer
```

### source.get_version
当`source.host`为`other`时需要，为一句bash语句，说明如何获取最新版本的版本号。

例如，获取 WPS Office 最新版本的版本号可以这么写：
```
source:
  host: other
  get_version: curl -s http://linux.wps.com/js/meta.js | grep 'var version' | sed 's/.*version = \"\(.*\)\".*/\1/g'
```

### source.method
指定如何构建软件包，可选参数为`build` `copy`。

选择`build`时，将从源代码构建整个软件包。此时还需要同时提供一个`debian-template`文件夹，存放deb包的元信息。其中的文件的`##VERSION`、`##RELEASE`字段将被替换为软件版本号和Debian发行版代号（例如buster）。可以参考 [moonplayer的构建文件](https://github.com/coslyk/debianzh-repo/tree/master/recipes/moonplayer) 来了解如何编写`debian-template`。

选择`copy`时，将直接复制已经构建好的deb包。

### source.package_url
当`source.method`为`other`时需要，指定软件包地址。可使用`##VERSION`字段表示版本号。

例如 ieaseMusic：
```
source:
  host: github
  repo: trazyn/ieaseMusic
  method: copy
  package_url: https://github.com/trazyn/ieaseMusic/releases/download/v##VERSION/ieaseMusic-##VERSION-linux-amd64.deb
```
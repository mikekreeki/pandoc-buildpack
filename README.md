# Pandoc Buildpack

A Heroku buildpack for [pandoc](http://pandoc.org).

### Installation

To install this buildpack run:

```
$ heroku buildpacks:add https://github.com/mikekreeki/pandoc-buildpack.git -a [YOUR-APP-NAME]
```

The buildpack will be installed on the next heroku deploy.

### What It Does

* The buildpack script downloads a prebuilt Linux amd64 tarball
from the [pandoc repository](https://github.com/jgm/pandoc/releases).
    * If the tarball already exists in the Heroku buildpack cache, the cached
    version will be used instead.
* The script then extracts the `pandoc` binary from this archive into `/app/vendor/pandoc/bin`.
* Finally, the script adds `/app/vendor/pandoc/bin` to the `PATH`.

For details, see the script in [bin/compile](bin/compile).

While the code tries to compensate as much as possible, and the read-me provides a list of dependencies, there is always an occasional stumbling point. This page should help resolve some of these stumbling blocks.

###Error: Cannot find module 'x':
This can occasionally be cause by multiple version of node (or node-gyp) being installed at the same time, or the installation was not successful.

One solution found to work *(tested on Debian V4.4.9-ti-r25 armv7l)*:
```
> npm install -g graceful-fs
> npm install -g nopt
> npm install -g npmlog
> npm install -g glob
> npm install -g rimraf
> npm install -g osenv
> npm install -g which
> npm install -g semver
> npm install -g mkdirp
> npm install -g tar
> npm install -g fstream
> npm install -g request
> npm install -g minimatch
```
These packages are all used by node-gyp v0.12.

### common.gypi not found:
This is due to a mix-up between node versions. Legacy references go by 'node' while later references go by 'nodejs'. node-gyp may be configured to use the later resulting in the above error.

One solution is to uninstall all instances of node, and attempt to reinstall.

There is also a second solution that doesn't require deleting or uninstalling
*(tested on Debian V4.4.9-ti-r25 armv7l)*:

`cp -rT /usr/include/node /usr/include/nodejs`

###fatal error: node.h: No such file or directory:
While the cause of this error isn't entirely clear, there is a solution that uses redundancy to solve the problem. Somewhere in the node-gyp configuration, the path to `/usr/include/node|nodejs` is not being recognized or set.

This however can be explicitly included by adding the following line to your *binding.gyp* file *(tested on Debian V4.4.9-ti-r25 armv7l)*:
```
"include_dirs": [
    "/usr/include/nodejs"
]
```
Welcome to the dry-roads wiki!

steps : Ref : https://docs.npmjs.com/updating-your-published-package-version-number

* change code and package.json in dryroads to new version. [ref PR](https://github.com/teachforindia-technology/dry-roads/pull/18) 
* merge changes to prod (master) branch
* on any local terminal add user to workspace using command `npm adduser` : This will ask for user name and password - enter values used to login to npm registry
* switch to gits master branch
* use command `npm publish` to publish changes to registry (you will get an email about successful publishing)
* Login to [npm registry ](https://www.npmjs.com/settings/teach-for-india/packages)and verify new version is visible in list.
* Update falafel (or any app that uses dry-roads) package.json to update dry-road's version to new version [Ref PR here](https://github.com/teachforindia-technology/falafel/pull/610) 

##Ubuntu
###First, we install our base software stack:

`$ sudo apt-get install git nodejs nodejs-legacy npm redis-server imagemagick build-essential`

If you want to use MongoDB, LevelDB, or another database instead of Redis please look at the Configuring Databases section.

If your package manager only installed a version of Node.js that is less than 0.8 (e.g. Ubuntu 12.10, 13.04), use ``node –version`` to determine your version of Node.js:

`$ sudo add-apt-repository ppa:chris-lea/node.js`

`$ sudo apt-get update && sudo apt-get dist-upgrade`

If you’d like to install Node.js v0.11, use the repository url ppa:chris-lea/node.js-devel instead. The npm is installed with the nodejs

Next, clone this repository

Obtain all of the dependencies required by NodeBB:

`$ cd nodebb`

`$ npm install`

Initiate the setup script by running the app with the setup flag:

`$ ./nodebb setup`

The default settings are for a local server running on the default port, with a redis store on the same machine/port.

Lastly, we run the forum.

`$ ./nodebb start`
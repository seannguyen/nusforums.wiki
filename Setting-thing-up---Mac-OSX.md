#OSX
###Required Software
First, install the following programs:

[http://nodejs.org/](http://nodejs.org/)

[http://brew.sh/](http://brew.sh/)

###Running NodeBB
Install redis with homebrew:

`brew install redis`

Clone repo, then enter directory:

`cd NodeBB`

Install dependencies:

`npm install`

Start redis server (database), in your terminal enter:

`redis-server`

Run interactive installation:

`node app.js --setup`

Run the webserver by:

`node app`

####And you’re done!
You can visit your forum at http://localhost:4567/
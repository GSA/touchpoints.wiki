These instructions assume running on OSX (the latest is Mojave)

# Getting Touchpoints up and running locally

### Ensure PostgreSQL is installed

* `brew install postgresql`

### Ensure Redis is installed

* `brew install redis`

### Ensure Login.gov is installed

* git clone `identity-idp` at https://github.com/18f/identity-idp
* run through their instructions
* get it running with `make run`

Login.gov should be running at http://localhost:3000

### Install and configure Touchpoints

* run `git clone git@github.com:GSA/touchpoints.git` the Touchpoints repository
* run `bundle` to install ruby dependencies
* run `rails s -3001` to start the server

Touchpoints should be running at http://localhost:3001
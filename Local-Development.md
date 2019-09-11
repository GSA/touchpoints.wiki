# Getting Touchpoints up and running locally

### Ensure PostgreSQL is installed

* `brew install postgresql`

### Ensure Redis is installed

* `brew install redis`

### Ensure Login.gov is installed

* git clone `identity-idp` at https://github.com/18f/identity-idp
* run through their instructions
* get it running with `make run`

### Install and configure Touchpoints

* run `git clone git@github.com:GSA/touchpoints.git` the Touchpoints repository
* run `bundle` to install ruby dependencies
* run `rails s` to start the server
* visit http://localhost:3000
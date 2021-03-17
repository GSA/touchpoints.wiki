> WORK IN PROGRESS ⚠️

Touchpoints can be run in a docker containers,
which provides a way for developers to get up and running easily, 
by handling dependencies in a consistent way.

### Preconfig:

1. Create an oauth app on Github and capture github_client_id & github_secret ( https://developer.github.com/apps/building-oauth-apps/creating-an-oauth-app/ )
1. Create S3 bucket on AWS and capture `AWS_ACCESS_KEY`, `AWS_SECRET`, `S3_BUCKET_NAME` & `AWS_REGION` - [HOWTO](https://medium.com/@shamnad.p.s/how-to-create-an-s3-bucket-and-aws-access-key-id-and-secret-access-key-for-accessing-it-5653b6e54337)

### Configure project

1. clone touchpoints with `git clone git@github.com:GSA/touchpoints.git`
1. `cd touchpoints`
1. `cp .env.sample .env`
1. edit .env and enter values for `GITHUB_CLIENT_ID`, `GITHUB_SECRET`, `S3_AWS_ACCESS_KEY_ID`, `S3_AWS_SECRET_ACCESS_KEY`, `S3_BUCKET_NAME` & `AWS_REGION` captured above
1. edit config/database.yml and uncomment host and user variables for development and test

### Build project

1. build docker images: `docker-compose up --build`
1. run db:create: `docker-compose exec website rails db:create`
1. run db:setup: `docker-compose exec website rails db:setup`

### Starting and stopping Docker container services

1. start - `docker-compose up`
1. stop - `docker-compose down`

### Accessing services

1. The web app can be accessed at http://localhost:3000
1. The postgresql port is exposed and can be accessed at localhost:5432

#### Note about first-time Setup

The first time you log into the web app using your GitHub credentials you will get an error stating your user has not been setup with an organization.

I did the following to resolve this issue:

1. open a rails console window: `docker-compose exec website rails c`
1. get my db user object: ">> u = User.where(email: my_email_address).first
1. update my organization_id and set my admin flag to super user
* *   u.organization_id =2
* *   u.admin = true
* *   u.save

For reference, default data is loaded via the `db/seeds.rb` file.

### Other useful commands

* Enter bash shell within any container: `docker-compose exec website/postgres/redis bash`
* list running containers `docker-compose ps`
* documentation: ( https://docs.docker.com/compose/reference/overview/ )




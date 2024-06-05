> [!WARNING]  
> This page is a draft, a draft that I intend to be finished with by 6/7/2024.

# Running Touchpoints in a local development environment

The minimal runnable instance of Touchpoints requires 3 components - Postgres, Redis and the Touchpoints app itself, which is a Ruby on Rails app. 

## Prerequisites
* Docker Desktop
* Ruby 3.1.4
* Homebrew is also helpful

## Preliminary setup

1. Clone the repo.
2. Copy `.env.sample` to `.env.development`.
3. Run `bundle install` to install Ruby gems.

When you run `bundle install`, you may see an error like "Gem::Ext::BuildError: ERROR: Failed to build gem native extension."
that complains about a missing PostgreSQL client library. If you have Postgres installed locally, you
should not see this error, but we're assuming you're running Postgres in Docker. The Ruby `pg` gem
doesn't require a complete Postgres installation, so you can get away with just installing the client library
`libpq`. Follow the instructions printed in the bundler output to do so and then run `bundle install` again.

## Set up authentication
In production, Touchpoints uses Login.gov for authentication. In development, you can either use
a sandbox version of Login.gov or you can integrate with Github authentication. You can also set up both methods but
note that a given email address (i.e., user) can only be associated with one or the other methods.

### Which to use?
GitHub authentication is easier to set up. Login.gov sandbox is closer to the production set-up.

### Authenticate with Login.gov sandbox
1. Follow [these instructions](https://developers.login.gov/testing/) to create an account for yourself in the Login.gov sandbox.
Continue following the instructions to create a team (containing just yourself) and an app. Use these settings:
Authentication Protocol: OpenID Connect Private Key JWT
Attribute Bundle: Check 'email'
Redirect URIs: http://localhost:3000/users/auth/login_dot_gov/callback
Certificate: Follow the instructions to create and upload a certificate.
2. Once the app has been created, update `.env.development`:
LOGIN_GOV_CLIENT_ID=the issuer field listed for your app
LOGIN_GOV_PRIVATE_KEY=the private key for the cert you generated
TODO - Note on formatting private key

### Authenticate with Github
1. Follow [these instructions](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/creating-an-oauth-app) to create an OAuth app in GitHub.
Use these settings:
Authorization callback URL: http://localhost:3000/users/auth/github/callback
Enable Device Flow: False
2. Once the app has been created, copy the client ID and client secret to the matching variables in `.env.development`.


### Configure your authenticated users
For either of the authentication methods, you will be asked to log in with an email address.
For whatever email you plan to use, set that email address as `DEVELOPER_EMAIL_ADDRESS` in `.env.development`. When you seed the database
in a later step, this email address will be added to the `users` table as an admin.

## Initialize the database

Start the database containers:

```bash
docker compose up -d db redis
```

Initialize Postgres - create all databases, load all schemas, and initialize with the seed data:
```angular2html
rails db:setup
```

## Run the Touchpoints application
```angular2html
rails server
```

Touchpoints should now be running at http://localhost:3000.

## Running the tests

# Running Touchpoints in a deployed sandbox environment


# Overview of Touchpoints architecture



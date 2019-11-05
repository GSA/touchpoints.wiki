> WORK IN PROGRESS ⚠️

Touchpoints can be run in a Docker container to provide a way for developers to get up and running easily, by handling many of the project's dependencies.

### Steps:

1. clone touchpoints
1. cd touchpoints
1. checkout github-auth branch
1. build docker images: "docker-compose up --build"
1. run db:create: "docker-compose exec website rails db:create"
1. run db:setup: "docker-compose exec website rails db:setup"
1. launch app at http://localhost:3000 and attempt to signin with github
1. You will get an org not found error. You will need to login to the rails console and find your github user and set his organization_id and admin flag. Then all will be good to run locally.
Touchpoints web application also uses a Service Worker.

Each environment runs an application instance that runs Sidekiq, a library to activate the Rails queue, which is stored in Redis.

* touchpoints-staging-sidekiq-worker
* touchpoints-demo-sidekiq-worker
* touchpoints-production-sidekiq-worker
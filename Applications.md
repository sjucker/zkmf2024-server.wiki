# Server
* Exposes a public and a secured (JWT) REST API for all CRUD-operations
* Certain oeprations can be accessed using the [Admin-UI](https://admin.zkmf2024.ch/)
* [GitHub](https://github.com/sjucker/zkmf2024-server)
* API
  * Public: https://zkmf2024-server.herokuapp.com/public/ping
  * Secured: https://zkmf2024-server.herokuapp.com/secured/auth
* Technologies
  * Java 21
  * Spring Boot
  * Angular with PrimeNG
  * Firebase Messaging
  * jOOQ
  * Cloudflare as CDN (for images)
* Infrastructure
  * [Heroku](https://dashboard.heroku.com/apps/zkmf2024-server)
  * [Cloudflare](https://dash.cloudflare.com)
  * [Heroku Postgres](https://data.heroku.com)
    * Running with [standard-0](https://elements.heroku.com/addons/heroku-postgresql) plan

# Website
* The public accessible [website](https://www.zkmf2024.ch) using the public REST API endpoints
* [GitHub](https://github.com/sjucker/zkmf2024-website)
* Technologies:
  * Nuxt (Vue)
  * Tailwind CSS
* Infrastructure
  * [Netlify](https://app.netlify.com/sites/zkmf2024/overview)


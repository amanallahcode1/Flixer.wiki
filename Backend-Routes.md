# API Routes

***

## This web app uses these API routes to create an application that feels dynamic and efficient for the user to not hit a direct refresh to visibly see changes made through certain interactions


***
## Movies
   * A logged in user may be able to swipe through a broad list of movies/shows. These will be accessed through a GET request to this route and can access one movie at a time.
     * This would be done asynchronously.
       * `GET /api/movies/:id`

***
## Streaming Service
   * A logged in user may be able to filter through popular streaming service and therefore make their query more accurate to their desire.
     * This would be done asynchronously.
       * `GET /api/streaming/:id`
       * `UPDATE /api/streaming/:id/`

***
## API PATHS
### Movies
  * `GET /api/movies/:id`
### Streaming Service
  * `GET /api/streaming/:id`
  * `UPDATE /api/streaming/:id/`
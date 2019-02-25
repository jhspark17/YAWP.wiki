## HTML
* `GET`
  * `/`
    * StaticPagesController#root
## API Endpoints
### `users`
* `POST`
  * `api/users`
    * sign up
* `GET`
  * `api/users/:id`
    * retrieve information and reviews of user
### `session`
* `POST`
  * `api/session`
    * signin
* `DELETE`
  * `api/session`
    * signout
### `business`
* `GET`
  * `api/business/business_id`
    * get specific business
### `reviews`
* `GET`
  * `api/business/business_id/reviews`
    * get all reviews of a business
* `POST`
  * `api/business/business_id/reviews`
    * write a review for a business
* `PATCH`
  * `api/reviews/id`
    * update a review
* `DELETE`
  * `api/reviews/id`
    * delete a review


 

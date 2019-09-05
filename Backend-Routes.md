# **HTML**
* `GET / StaticPages#root`

# **API Endpoints**
### `users`
* `GET /api/users`
* `POST /api/users`

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `courses`
* `GET /api/courses` - returns all searched courses
* `GET /api/courses/:id` - returns a specific course
* `POST /api/courses` - creates a course
* `PATCH /api/courses/:id` - edits a course
* `DELETE /api/courses/:id` - deletes a course

### `lectures`
* `GET /api/lectures` - returns all lectures
* `POST /api/lectures` - creates a lecture
* `PATCH /api/lectures/:id` - edits a lecture
* `DELETE /api/lectures/:id` - deletes a lecture

### `reviews`
* `GET /api/reviews` - returns all reviews
* `GET /api/reviews/:id` - returns a specific review
* `POST /api/reviews` - creates a review
* `DELETE /api/reviews/:id` - deletes a review
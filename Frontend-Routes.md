# Frontend Routes
Our components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
      * Main Content
      * `Footer`
These Routes (defined within `App`) will be the content between the `NavBar` and `Footer`:
* `/`
   * `HomePage`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/courses`
   * `CourseIndex`
* `/courses/:course_id`
   * `CourseShow`
* `/:user_id`
   * `UserShow`
* `/courses/lectures`
   * `LectureIndex`
* `/courses/lectures/:lecture_id`
   * `LectureShow`
* `/cart`
   * `CartShow`
* `/wishlist`
   * `WishListShow`
* `/courses/reviews`
   * `CourseReviewIndex`
* `/courses/reviews/:review_id`
   * `ReviewShow`
* `/users/reviews`
   * `UsersReview`
* `/users/reviews/:review_id`
   * `UsersReviewShow`




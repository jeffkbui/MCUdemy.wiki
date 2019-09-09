# `user`

| column name      | data type        | details                     |
| ---------------- |:----------------:| ---------------------------:|
|`id`         |integer           | primary_key, not null, presence: true |
| `first_name`       | string           | not null, presence: true |
| `last_name`      | string           | not null, presence: true |
| `email`          | string           | not null, unique: true, presence: true |
| `password_digest`  | string           | not null, presence: true |
| `session_token`   | string           | not null, presence: true |
| `instructor_id`    | integer          |                             |
* index on: `first_name`
* index on: `last_name`
* index on: `email`, `unique: true`
* index on: `session_token`
  * `instructor_id` references `user` table

# `courses`
| column name      | data type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`id`         |integer           | primary_key, not null, presence: true |
|`title`             |string            | not null, unique: true, presence: true              |
|`description`       |text            | not null, presence: true              |
|`student_id`        |integer           | foreign_key                              |
|`instructor_id`     |integer           | foreign_key, null: false, presence: true |
|`price`             |float             | not null, presence: true              |
|`duration`          |string            | not null, presence: true              |
|`cart_id`     |integer           | foreign_key|
|`wishlist_id`     |integer           | foreign_key|
* index on: `title`, `unique: true`
  * `student_id` references `user` table
  * `instructor_id` references `user` table
  * `cart_id` references `cart` table
  * `wishlist_id` references `wishlist` table

# `lectures`
| column name      | data type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`id`         |integer           | primary_key, not null, presence: true |
|`title`             |string            | not null, presence: true              |
|`body`              |text            | not null, presence: true              | 
|`author_id`         |integer           | foreign_key, not null, presence: true |
|`course_id`          |integer           | foreign_key, not null, presence: true              |
|`duration`          |integer           | not null, presence: true              |
  * `author_id` references `user` table

# `reviews`
| column name      | data type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`id`         |integer           | primary_key, not null, presence: true |
|`title`             |string            | not null, presence: true              |
|`body`              |text            | not null, presence: true              |
|`rating`            |integer           | not null, presence: true              |
|`author_id`         |integer           | foreign_key, not null, presence: true |
|`course_id`         |integer           | foreign_key, not null, presence: true |
  * `author_id` references `user` table
  * `course_id` references `courses` table
  
# `cart`
| column name      | data type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`id`         |integer           | primary_key, not null, presence: true |
|`owner_id`          |integer           | foreign_key, not null, presence: true |
  * `owner_id` references `user` table

# `wishlist`
| column name      | data type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`id`         |integer           | primary_key, not null, presence: true |
|`owner_id`          |integer           | foreign_key, not null, presence: true |  
  * `owner_id` references `user` table
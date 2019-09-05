# `user`

| column name      | date type        | details                     |
| ---------------- |:----------------:| ---------------------------:|
| `first_name`       | string           | not null, presence: true |
| `last_name`      | string           | not null, presence: true |
| `email`          | string           | not null, presence: true |
| `password_digest`  | string           | not null, presence: true |
| `session_token`   | string           | not null, presence: true |
| `instructor_id`    | integer          |                             |
* index on: `first_name`
* index on: `last_name`
* index on: `email`, `unique: true`

# `courses`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`title`             |string            | not null, presence: true              |
|`description`       |string            | not null, presence: true              |
|`student_id`        |integer           | foreign_key                              |
|`instructor_id`     |integer           | foreign_key, null: false, presence: true |
|`price`             |float             | not null, presence: true              |
|`duration`          |string            | not null, presence: true              |
* index on: `title`, `unique: true`

# `lectures`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`title`             |string            | not null, presence: true              |
|`body`              |string            | not null, presence: true              | 
|`author_id`         |integer           | foreign_key, null: false, presence: true |
|`duration`          |integer           | not null, presence: true              |

# `reviews`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`title`             |string            | not null, presence: true              |
|`body`              |string            | not null, presence: true              |
|`rating`            |integer           | not null, presence: true              |
|`author_id`         |integer           | foreign_key, not null, presence: true |
|`course_id`         |integer           | foreign_key, not null, presence: true |
  
# `cart`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`course_id`         |integer           | foreign_key, not null, presence: true |
|`owner_id`          |integer           | foreign_key, not null, presence: true |

# `wishlist`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`course_id`         |integer           | foreign_key, not null, presence: true |
|`owner_id`          |integer           | foreign_key, not null, presence: true |  
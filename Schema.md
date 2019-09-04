# `user`

| column name      | date type        | details                     |
| ---------------- |:----------------:| ---------------------------:|
| `first_name`       | string           | null: false, presence: true |
| `last_name`      | string           | null: false, presence: true |
| `email`          | string           | null: false, presence: true |
| `password_digest`  | string           | null: false, presence: true |
| `session_token`   | string           | null: false, presence: true |
| `instructor_id`    | integer          |                             |
* index on: `first_name`
* index on: `last_name`
* index on: `email`, `unique: true`

# `courses`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`title`             |string            | null: false, presence: true              |
|`description`       |string            | null: false, presence: true              |
|`student_id`        |integer           | foreign_key                              |
|`instructor_id`     |integer           | foreign_key, null: false, presence: true |
|`price`             |float             | null: false, presence: true              |
|`duration`          |string            | null: false, presence: true              |
* index on: `title`, `unique: true`

# `lectures`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`title`             |string            | null: false, presence: true              |
|`body`              |string            | null: false, presence: true              | 
|`author_id`         |integer           | foreign_key, null: false, presence: true |
|`duration`          |integer           | null: false, presence: true              |

# `reviews`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`title`             |string            | null: false, presence: true              |
|`body`              |string            | null: false, presence: true              |
|`rating`            |integer           | null: false, presence: true              |
|`author_id`         |integer           | foreign_key, null: false, presence: true |
|`course_id`         |integer           | foreign_key, null: false, presence: true |
  
# `cart`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`course_id`         |integer           | foreign_key, null: false, presence: true |
|`owner_id`          |integer           | foreign_key, null: false, presence: true |

# `wishlist`
| column name      | date type        | details                                  |
| ---------------- |:----------------:| ----------------------------------------:|
|`course_id`         |integer           | foreign_key, null: false, presence: true |
|`owner_id`          |integer           | foreign_key, null: false, presence: true |  
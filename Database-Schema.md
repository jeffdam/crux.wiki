## `users`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`image_url`|string||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `areas`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`parent_id`|integer|indexed, foreign key|
|`author_id`|integer|indexed, foreign key|
|`name`|string|not null|
|`description`|text|not null|
|`getting_there`|text|not null|
|`latitude`|float|not null|
|`longitude`|float|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `parent_id` references `areas`
* index on `parent_id`
* `author_id` references `users`
* index on `author_id`

## `area_comments`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`area_id`|integer|not null, indexed, foreign key|
|`author_id`|integer|not null, indexed, foreign key|
|`body`|text|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `area_id` references `areas`
* index on `area_id`
* `author_id` references `users`
* index on `author_id`

## `area_photos`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`area_id`|integer|not null, indexed, foreign key|
|`author_id`|integer|not null, indexed, foreign key|
|`image_url`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `area_id` references `areas`
* index on `area_id`
* `author_id` references `users`
* index on `author_id`

## `routes`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`first_ascensionist_id`|integer|foreign key|
|`author_id`|integer|not null, indexed, foreign key|
|`length`|integer|not null|
|`pitches`|integer||
|`route_type`|string|not null, indexed|
|`safety`|string||
|`grade`|string|not null, indexed|
|`description`|text|not null|
|`getting_there`|text|not null|
|`protection`|string|not null|
|`area_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `first_ascensionist_id` references `users`
* index on `first_ascensionist_id`
* `area_id` references `areas`
* index on `area_id`
* `author_id` references `users`
* index on `author_id`
* index on `route_type`

## `route_comments`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`route_id`|integer|not null, indexed, foreign key|
|`author_id`|integer|not null, indexed, foreign key|
|`body`|text|not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`
* index on `author_id`
* `route_id` references `route`
* index on `route_id`

## `route_photos`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`route_id`|integer|not null, indexed, foreign key|
|`author_id`|integer|not null, indexed, foreign key|
|`image_url`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `route_id` references `route`
* index on `route_id`
* `author_id` references `users`
* index on `author_id`
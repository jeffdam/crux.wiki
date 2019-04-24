## `users`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `areas`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`parent_id`|integer|indexed|
|`title`|string|not null|
|`description`|text|not null|
|`getting_there`|text|not null|
|`latitude`|float|not null|
|`longitude`|float|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `parent_id` references `areas`
* index on `parent_id`

## `area_comment`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`author_id`|integer|not null, indexed|
|`body`|text|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`
* index on `author_id`

## `routes`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`name`|string|not null|
|`first_ascensionist_id`|integer||
|`author_id`|integer|not null, indexed|
|`length`|integer|not null|
|`pitches`|integer||
|`route_type`|string|not null, indexed|
|`safety`|string|not null|
|`grade`|string|not null, indexed|
|`description`|text|not null|
|`getting_there`|text|not null|
|`protection`|string|not null|
|`area_id`|integer|not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `first_ascensionist_id` references `users`
* index on `first_ascensionist_id`
* `area_id` references `areas`
* index on `area_id`
* index on `route_type`
* `author_id` references `users`
* index on `author_id`

## `route_comment`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`author_id`|integer|not null, indexed|
|`body`|text|not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`
* index on `author_id`

## `ticks`
|Column Name|Data Type|Details|
|---|:-:|---|
|`id`|integer|not null, primary key|
|`author_id`|integer|not null, indexed|
|`route_id`|integer|not null, indexed|
|`date`|date|not null|
|`style`|string||
|`pitches`|integer||
|`notes`| text ||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`
* `route_id` references `routes`
* index on `author_id`
* index on `route_id`
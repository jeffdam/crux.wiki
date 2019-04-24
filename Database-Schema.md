## users
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|username|string|not null, indexed|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## areas
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|parent_id|integer|indexed|
|title|string|not null|
|description|text|not null|
|directions|text|not null|
|latitude|float|not null|
|longitude|float|not null|

## area_comment
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|author_id|integer|not null, indexed|
|body|text|not null|

## routes
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|name|string|not null|
|first_ascensionist_id|integer||
|length|integer|not null|
|pitches|integer|not null|
|route_type|string|not null, indexed|
|rating|integer|not null, indexed|
|safety|string|not null|
|grade|string|not null, indexed|
|description|text|not null|
|getting_there|text|not null|
|protextion|string|not null|
|area_id|integer|not null, indexed|

## RouteComment
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|author_id|integer|not null, indexed|
|body|text|not null, indexed|

## Ticks (completed routes)
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|not null, primary key|
|author_id|integer|not null, indexed|
|route_id|integer|not null, indexed|
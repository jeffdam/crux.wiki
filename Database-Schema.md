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
|id|integer|null:false|
|parent_id|integer||
|title|string|null:false
|description|text|null:false
|directions|text|null:false
|latitude|float|null:false
|longitude|float|null:false

## area_comment
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|null:false|
|author_id|integer|null:false|
|body|text|null:false|

## routes
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|null:false|
|name|string|null:false|
|first_ascensionist_id|integer||
|length|integer|null:false|
|pitches|integer|null:false|
|route_type|string|null:false, inclusion {[Boulder,Sport, Trad]}
|Rating, null:false|
|Safety, null:false|
|Grade, null:false|
|Description, null:false|
|Location(getting there), null:false|
|Protection, null:false|

RouteComment
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|null:false|
author_id, null:false
Body, null:false

Ticks (completed routes)
|Column Name|Data Type|Details|
|---|:-:|---|
|id|integer|null:false|
User_id, null:false
Route_id, null:false

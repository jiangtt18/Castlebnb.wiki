# Schema

##  Users

| column type | data type | details|
| ----------- | --------- | ------ |
|id |integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null|
|password_digest|string|not null|
|session_token|string|not null,indexed, unique|
|img_url|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null
user has many bookings; user has many reviews;

## Spot
| column type | data type | details|
| ----------- | --------- | ------ |
|id |integer|not null, primary key|
|user_id |integer|not null, foreign key|
|title|string|not null|
|description|text||
|bed_room|integer ||
|bath_room|integer ||
|price|float|not null|
|is_heating|boolean||
|is_A/C|boolean||
|is_wifi|boolean||
|longitude|float||
|latitude|float||
|city|string||
|country|string||
|created_at|datetime|not null|
|updated_at|datetime|not null
spot has many reviews; spot has many images;

##  Reviews

| column type | data type | details|
| ----------- | --------- | ------ |
|id |integer|not null, primary key|
|room_id|integer|not null|
|booking_id|integer|not null|
|comment|text|not null|
|star|float|
| accuracy |float|not null|
| communication |float|not null|
| location |float|not null|
| value |float|not null|
| checkin |float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null
review belongs to user; review belongs to spot

##  Booking

| column type | data type | details|
| ----------- | --------- | ------ |
|user_id |integer|not null|
|room_id|string|not null|
|start_date|string|not null|
|end_date|string|not null|
|price|string|not null|
|num_guests|integer||
|created_at|datetime|not null|
|updated_at|datetime|not null

booking belongs to user

##  CastleImage
| column type | data type | details|
| ----------- | --------- | ------ |
|room_id |integer|not null|
|img_url |string|not null|

image belongs to spot
# Schema

##  Users

| column type | data type | details|
| ----------- | --------- | ------ |
|`id` |integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null,indexed|
|`img_url`|string|*|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null
* user has many bookings;
* user has many reviews;
* *write ensure_img_url method 

## Spot
| column type | data type | details|
| ----------- | --------- | ------ |
|`id` |integer|not null, primary key|
|`user_id` |integer|not null, indexed, foreign key|
|`title`|string|not null|
|`description`|text||
|`bed_room`|integer ||
|`bath_room`|integer ||
|`price`|float|not null|
|`is_heating`|boolean||
|`is_A/C`|boolean||
|`is_wifi`|boolean||
|`longitude`|float||
|`latitude`|float||
|`city`|string||
|`country`|string||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null
* spot has many reviews; 
* spot has many images; 
* spot has many bookings

##  Reviews

| column type | data type | details|
| ----------- | --------- | ------ |
|`id` |integer|not null, primary key|
|`castle_id`|integer|not null, indexed, foreign key|
|`user_id`|integer|not null, indexed, foreign key|
|`comment`|text|allow_nil|
| `accuracy` |float|not null, include:[1,2,3,4,5]|
| `communication` |float|not null,include:[1,2,3,4,5]|
| `location` |float|not null,include:[1,2,3,4,5]|
| `value` |float|not null,include:[1,2,3,4,5]|
| `checkin` |float|not null,include:[1,2,3,4,5]|
| `num_reviewers` |integer|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null
* review belongs to user; 
* review belongs to spot;
* Total average star will be based on each categories(accuracy,communication,location,value,checkin)

##  Booking

| column type | data type | details|
| ----------- | --------- | ------ |
|`id` |integer|not null, primary key|
|`user_id` |integer|not null, indexed, foreign key|
|`castle_id`|string|not null, indexed, foreign key|
|`start_date`|string|not null|
|`end_date`|string|not null|
|`pricePerDay`|integer|not null|
|`days`|integer|not null|
|`num_guests`|integer||
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null

* booking belongs to user; 
* booking belongs to spot;

##  CastleImage
| column type | data type | details|
| ----------- | --------- | ------ |
|`id` |integer|not null, primary key|
|`castle_id` |integer|not null, indexed, foreign key|
|`img_url` |string|not null|

* image belongs to spot
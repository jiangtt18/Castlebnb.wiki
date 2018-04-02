# Schema

##  Users

| column type | data type | details|
| ----------- | --------- | ------ |
|id |integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null|
|password_digest|string|not null|
|session_token|string|not null,indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null

## Spot(room?)
| column type | data type | details|
| ----------- | --------- | ------ |
|id |integer|not null, primary key|
|user_id |integer|not null, foreign key|
|bed_room|integer ||
|bath_room|integer ||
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


##  Reviews

| column type | data type | details|
| ----------- | --------- | ------ |
|id |integer|not null, primary key|
|comment|text|not null|
|star|integer|
|room_id|integer|not null|
|booking_id|integer|not null|
|host_id|integer|not null|
| accuracy |integer|not null|
| communication |integer|not null|
| location |integer|not null|
| value |integer|not null|
| checkin |integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null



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


##  image
| column type | data type | details|
| ----------- | --------- | ------ |
|room_id |integer|not null|
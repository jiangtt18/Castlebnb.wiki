# Schema

##  Users

| column type | data type | details|
| ----------- | --------- | ------ |
|id |integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null|
|password_digest|string|not null|
|session_token|string|not null,indexed, unique|
|image_url|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null
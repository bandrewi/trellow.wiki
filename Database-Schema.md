![Trellow](https://user-images.githubusercontent.com/92858393/167687955-6780b3c1-5edb-44c8-84b7-a41cc2ccfe03.png)

# Users

column name | type | constraints
--- | --- | ---
id | integer | primary key
first_name | string | not null
last_name | string | not null
email | string | not null, unique 
hashed_password | string | not null

# Boards

column name | type | constraints
--- | --- | ---
id | integer | primary key
title | string | not null
user_id | integer | not null

# Lists

column name | type | constraints
--- | --- | ---
id | integer | primary key
order | integer | not null
title | string | not null
user_id | integer | not null
board_id | integer | not null

# Cards

column name | type | constraints
--- | --- | ---
id | integer | primary key
order | integer | not null
title | string | not null
user_id | integer | not null
list_id | integer | not null
![Trellow](https://user-images.githubusercontent.com/92858393/167741395-f0a8f54c-e3f3-4c1f-bd1e-f0195ccb5f2e.png)

# Users
column name | type | constraints
--- | --- | ---
id | integer | primary key
first_name | string | not null
last_name | string | not null
email | string | not null, unique 
hashed_password | string | not null
created_at | datetime |
updated_at | datetime |

# Boards
column name | type | constraints
--- | --- | ---
id | integer | primary key
title | string | not null
user_id | integer | not null
created_at | datetime |
updated_at | datetime |
* user_id references Users table

# Lists
column name | type | constraints
--- | --- | ---
id | integer | primary key
order | integer | not null
title | string | not null
user_id | integer | not null
board_id | integer | not null
created_at | datetime |
updated_at | datetime |
* user_id references Users table
* board_id references Boards table

# Cards
column name | type | constraints
--- | --- | ---
id | integer | primary key
order | integer | not null
title | string | not null
description | string |
user_id | integer | not null
list_id | integer | not null
created_at | datetime |
updated_at | datetime |
* user_id references Users table
* list_id references Lists table
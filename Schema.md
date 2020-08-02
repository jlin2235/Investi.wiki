### users
Column_name | Type | Constraints 
--- | --- | --- |
id | integer | not null, primary key
email | string | not null, unique, indexed
first_name | string | not null
last_name | string | not null
balance | integer | not null	
password_digest | string | not null
session_token | string | not null, unique, indexed
created_at | datetime | not null
updated_at | datetime |not null

### portfolios
Column_name | Type | Constraints
--- | --- | --- |
id |integer | not null, primary key
user_id | integer | Foreign key, indexed, not null, unique
stock_details_id | Integer | Foreign key, indexed, not null, unique
num_shares | Float | Not null
created_at | datetime | not null
updated_at | datetime | not null

foreign_key: user_id 

foreign_key: stock_detail_id

### stock_details
Column_name | Type | Constraints
--- | --- | --- |
id | integer | not null, primary key
Company | String | Not null
symbol | Integer | Not null
price | decimal | not null
created_at | datetime | not null
updated_at | datetime | not null

### watchlists
Column_name | Type | Constraints
--- | --- | --- |
id | integer | not null, primary key
stock_id | integer |Foreign key, indexed, not null, unique
created_at | datetime | not null
updated_at | datetime | not null

foreign_key: stock_id

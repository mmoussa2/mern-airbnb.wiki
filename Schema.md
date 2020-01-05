# users

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| first_name  | string  | not null  |
| last_name  | string  | not null  |
| email  | string  | not null, indexed, unique  |
| password_digest  | string  | not null |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

# properties

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed, foreign key  |
| name  | string  | not null  |
| description  | string  | not null  |
| address  | string  | not null  |
| is_available  | boolean  | not null  |
| start_date  | datetime  | not null |
| end_date  | datetime  | not null |
| price  | integer  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

# property_images

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| property_id  | integer  | not null, indexed, foreign key  |
| image_url  | string  | not null  |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

# booking

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| property_id  | integer  | not null, indexed, foreign key  |
| user_id  | integer | not null, indexed, foreign key  |
| checkin_date  | datetime  | not null |
| checkout_date  | datetime  | not null |
| is_canceled  | boolean  | not null |
| canceled_date  | datetime  
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
 
# transactions

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| booking_id  | integer  | not null, indexed, foreign key  |
| receiver_id  | integer  | not null, indexed, foreign key  |
| payee_id  | integer  | not null, indexed, foreign key  |
| amount  | interger  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

# property-reviews

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| booking_id  | integer  | not null, indexed, foreign key  |
| property_id  | integer  | not null, indexed, foreign key  |
| user_id  | integer  | not null, indexed, foreign key  |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

![bundle-of-joy-schema](https://github.com/user-attachments/assets/ee754f94-c5a2-4ea1-9bc2-1a04badb0cb6)
Table users {
  id integer [primary key]
  username varchar(50) [not null, unique]
  first_name varchar(255) [not null]
  last_name varchar(255) [not null]
  email varchar(255) [not null, unique]
  hashed_password varchar(255) [not null]
  user_image_url varchar(2000) [null]
}

Table kids {
  id integer [primary key]
  user_id integer [ref: > users.id]
  name varchar(255) [not null]
  birth_date date [not null]
  relationship varchar(50) [not null]
  kid_image_url varchar(2000) [null]
}

Table daily_logs {
  id integer [primary key]
  kid_id integer [ref: > kids.id]
  title varchar(50) [not null]
  content varchar(2000) [not null]
  image_url varchar(2000) [not null]
  created_at datetime [not null ]
}

Table friendships {
    id integer [primary key]
    user_id integer  [not null, ref: > users.id]
    friend_id integer [not null, ref: > users.id]
    status varchar(10) [not null] //'pending', 'accepted', 'declined'
}

Table likes {
  id integer [primary key]
  user_id integer [ref: > users.id]
  daily_log_id integer [ref: > daily_logs.id]
}

Table comments {
  id integer [primary key]
  user_id integer [ref: > users.id]
  daily_logs_id integer [ref: > daily_logs.id]
  comment varchar(255) [not null]
  created_at datetime [not null]
}